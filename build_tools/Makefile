# This worked well when compiling locally because Make could figure out which files had been
# modified since the last build. However, this cannot work when building online using a fresh
# checkout. It just rebuilds everything!!

.DEFAULT_GOAL:=all



########################################################################################################################
# INPUT FILES
########################################################################################################################
SRC_DIR:=../src
SRC_HTML_ROOT_DIR:=$(SRC_DIR)/html
SRC_HTML_DIRS:=$(shell find "$(SRC_HTML_ROOT_DIR)" -type d)
SRC_NO_WATERMARK_IMAGE_DIR:=$(SRC_DIR)/images
SRC_IMAGE_DIR:=$(SRC_DIR)/images/jeh-tech
SRC_JAVASCRIPT_DIR:=$(SRC_DIR)/javascript
SRC_CSS_DIR:=$(SRC_DIR)/css

ifdef GITHUB__BUILD
# This is a dirty little hack for github builds to avoid building the entire repo! Make cannot, on its own, figure
# out what needs to be rebuilt as this will be a fresh checkout, never before built!
LAST_COMMIT_ID:=$(shell git log --oneline --format="%H" -1)
SRC_ALL_FILES:=$(addprefix ../,$(filter src/%,$(shell git diff-tree --no-commit-id $(LAST_COMMIT_ID) -r | awk '$$5!="D" {print $$6}')))
SRC_DELETED_FILES:=$(addprefix ../,$(filter src/%,$(shell git diff-tree --no-commit-id $(LAST_COMMIT_ID) -r | awk '$$5=="D" {print $$6}')))
SRC_MD_FILES:=$(filter %.md,$(SRC_ALL_FILES))
SRC_HTML_FILES:=$(filter %.html,$(SRC_ALL_FILES)) $(patsubst %.md,%.html,$(SRC_MD_FILES))
SRC_CSS_FILES :=$(filter %.css,$(SRC_ALL_FILES))
# Image files is filtered below so can set to all files in the last commit
# CAUTION!!!! Here I am assuming that the no-watermark directory is a parent of the with-watermark directory... 
#             This isn't great as ideally I should treat paths as independent. Fuck it!
SRC_ALL_IMAGE_FILES:=$(sort $(filter $(SRC_IMAGE_DIR)/% $(SRC_NO_WATERMARK_IMAGE_DIR)/%,$(SRC_ALL_FILES)))
SRC_IMAGE_FILES:=$(filter $(SRC_IMAGE_DIR)/%,$(SRC_ALL_IMAGE_FILES))
SRC_NO_WATERMARK_IMAGE_FILES:=$(filter-out $(SRC_IMAGE_DIR)/%,$(SRC_ALL_FILES))

else

# Anything-but-github build - do all the files - Make will figure out what actually needs to be rebuilt
SRC_HTML_FILES:=$(shell find "$(SRC_HTML_ROOT_DIR)" -type f -name "*.html")
SRC_CSS_FILES := $(shell find "$(SRC_CSS_DIR)" -type f -name "*.css")
# Image files is filtered below so can set to all files in the image dir
SRC_IMAGE_FILES:=$(shell find "$(SRC_IMAGE_DIR)" -type f)
SRC_NO_WATERMARK_IMAGE_FILES:=$(shell find "$(SRC_NO_WATERMARK_IMAGE_DIR)" -maxdepth 1 -type f)
endif

SRC_NO_WATERMARK_IMAGE_FILES:=$(filter %.png %.gif %.mp4 %.svg %.jpg %.jpeg %.tif,$(SRC_NO_WATERMARK_IMAGE_FILES))
SRC_IMAGE_FILES:=$(filter %.png %.gif %.mp4 %.svg %.jpg %.jpeg %.tif,$(SRC_IMAGE_FILES))
SRC_JAVASCRIPT_MANIFEST := $(SRC_JAVASCRIPT_DIR)/contents.txt
SRC_JAVASCRIPT_FILES := $(addprefix $(SRC_JAVASCRIPT_DIR)/,$(shell cat "$(SRC_JAVASCRIPT_MANIFEST)"))
SRC_PREMINIFIED_JAVASCRIPT_FILES := $(filter $(SRC_JAVASCRIPT_DIR)/mermaid.min.js,$(SRC_JAVASCRIPT_FILES))



########################################################################################################################
# OUTPUT FILES
########################################################################################################################

OUTPUT_DIR=../output

DST_HTML_ROOT_DIR:=$(OUTPUT_DIR)/site
DST_HTML_DIRS:=$(patsubst $(SRC_HTML_ROOT_DIR)%,$(DST_HTML_ROOT_DIR)%,$(SRC_HTML_DIRS))
DST_HTML_FILES:=$(patsubst $(SRC_HTML_ROOT_DIR)%,$(DST_HTML_ROOT_DIR)%,$(SRC_HTML_FILES))

DST_NO_WATERMARK_IMAGE_DIR:=$(DST_HTML_ROOT_DIR)/images
DST_NO_WATERMARK_IMAGE_FILES:=$(patsubst $(SRC_NO_WATERMARK_IMAGE_DIR)%,$(DST_NO_WATERMARK_IMAGE_DIR)%,$(SRC_NO_WATERMARK_IMAGE_FILES))
DST_IMAGE_DIR:=$(DST_HTML_ROOT_DIR)/images/jeh-tech
DST_IMAGE_FILES:=$(patsubst $(SRC_IMAGE_DIR)%,$(DST_IMAGE_DIR)%,$(SRC_IMAGE_FILES))

DEP_DIR:=$(OUTPUT_DIR)/deps
DEP_FILES:=$(patsubst %.html,%.d,$(patsubst $(DST_HTML_ROOT_DIR)%,$(DEP_DIR)%,$(DST_HTML_FILES)))



########################################################################################################################
# MACROS 
########################################################################################################################

#
# MACRO generates the HTML rules that take HTML files from the source directory into the built
# directory.
#
# The dependencies are a little note worthy: the output-html file is dependent on snippets in
# the source directory - the src-html file is *not* dependent on the snippet as this doesn't
# get generated!
#
# Args:
#    $1 - The root *source* HTML directory
#    $2 - The *source* HTML directory under and including $1 that will be mirrored in the built
#         directory.
#    $3 - The root *destination* HTML directory
#
# Urg! Its hard to grok coming back to this some time later. Using the marvellous remake:
#     remake<7> print SRC_HTML_DIRS
#         Makefile:9 (origin: makefile) SRC_HTML_DIRS = ../src/html ../src/html/python ../src/html/mathsy_stuff ../src/html/c_and_cpp ../src/html/dsp
#
#     remake<9> expand $(call generate_html_rules,$(SRC_HTML_ROOT_DIR),../src/html,$(DST_HTML_ROOT_DIR))
#         # The .d file depends on the source .html file. If that changes the dependencies must be regenerated.
#         ../output/deps/%.d: ../output/site/%.html | ../output/deps
#                 @python3 generate_snippet_dependencies.py "../src/html" "../output/site" "$(patsubst %.d,%.html,$(patsubst ../output/deps%,../src/html%,$@))" "$@" 
#   
#         # The destination .html file depends on the source .html file and the links.html, which all JEHTech
#         # pages depend on.
#         ../output/site/%.html: ../src/html/%.html ../src/html/_links.html | ../output/site 
#                 @./generate_html.sh "$<" "$@" "../output/site"
#
#         ../output/site:
#                 @mkdir --parents "$@"
#
#         ../output/deps:
#                 @mkdir --parents "$@"
#
#     remake<8> expand $(call generate_html_rules,$(SRC_HTML_ROOT_DIR),../src/html/python,$(DST_HTML_ROOT_DIR))
#         # The .d file depends on the source .html file. If that changes the dependencies must be regenerated.
#         ../output/deps/python/%.d: ../output/site/python/%.html | ../output/deps/python
#                 @python3 generate_snippet_dependencies.py "../src/html" "../output/site" "$(patsubst %.d,%.html,$(patsubst ../output/deps%,../src/html%,$@))" "$@"
#
#         # The destination .html file depends on the source .html file and the links.html, which all JEHTech
#         # pages depend on.
#         ../output/site/python/%.html: ../src/html/python/%.html ../src/html/_links.html | ../output/site/python 
#                 @./generate_html.sh "$<" "$@" "../output/site"
#
#         ../output/site/python:
#                 @mkdir --parents "$@"
#   
#         ../output/deps/python:
#                 @mkdir --parents "$@"
#         remake<10> 
#
define generate_html_rules
# The .d file depends on the source .html file. If that changes the dependencies must be regenerated.
$(patsubst $(1)%,$(DEP_DIR)%,$(2))/%.d: $(patsubst $(1)%,$(3)%,$(2))/%.html | $(patsubst $(1)%,$(DEP_DIR)%,$(2))
	@python3 generate_snippet_dependencies.py \
        "$(1)" \
        "$(3)" \
        "$$(patsubst %.d,%.html,$$(patsubst $(DEP_DIR)%,$(1)%,$$@))" \
        "$$@"

# Each page depends on its HTML template, the shared links, and the snippet processor.
$(patsubst $(1)%,$(3)%,$(2))/%.html: $(2)/%.html $(1)/_links.html process_snippets.py | $(patsubst $(1)%,$(3)%,$(2))
	@./generate_html.sh "$$<" "$$@" "$(3)"

$(patsubst $(1)%,$(3)%,$(2)):
	@mkdir --parents "$$@"

$(patsubst $(1)%,$(DEP_DIR)%,$(2)):
	@mkdir --parents "$$@"
endef


#
# MACRO generates the site images, most of which are watermarked versions of the source images.
#
# Args:
#    $1 - The source image file
define generate_images_rules
$(patsubst $(SRC_IMAGE_DIR)%,$(DST_IMAGE_DIR)%,$(1)): $(1)
	@echo "Generating $$@ (rule=(patsubst $(SRC_IMAGE_DIR)%,$(DST_IMAGE_DIR)%,$(1)): $(1))"
	@mkdir --parents "$$$$(dirname "$$@")" 1>/dev/null 2>&1 || true
	@IMG_FILENAME=$$$$(basename "$$<"); \
        IMG_EXT="$$$${IMG_FILENAME##*.}"; \
        if [ "$$$${IMG_EXT}" != "mp4" ] && [ "$$$${IMG_EXT}" != "svg" ]; then \
            python3 watermark_image.py "$$<" "../src/fonts/GoudyStM-webfont.ttf" "$$@"; \
        else \
            cp "$$<" "$$@"; \
        fi
endef

define generate_unwatermarked_image_rules
$(patsubst $(SRC_NO_WATERMARK_IMAGE_DIR)%,$(DST_NO_WATERMARK_IMAGE_DIR)%,$(1)): $(1)
	@echo "Generating $$@ without watermark"
	@mkdir --parents "$$$$(dirname "$$@")" 1>/dev/null 2>&1 || true
	@cp "$$<" "$$@";
endef



########################################################################################################################
# RULES
########################################################################################################################

.PHONY: dump
dump:
	git log --oneline --format="%H" -1
	git diff-tree --no-commit-id $(LAST_COMMIT_ID) -r | awk '$$5!="D" {print $$6}'
	@echo "DEP_DIR = $(DEP_DIR)"
	@echo "DEP_FILES = $(DEP_FILES)"
	@echo "DST_HTML_DIRS = $(DST_HTML_DIRS)"
	@echo "DST_HTML_FILES = $(DST_HTML_FILES)"
	@echo "DST_HTML_ROOT_DIR = $(DST_HTML_ROOT_DIR)"
	@echo "DST_IMAGE_DIR = $(DST_IMAGE_DIR)"
	@echo "DST_IMAGE_FILES = $(DST_IMAGE_FILES)"
	@echo "DST_NO_WATERMARK_IMAGE_DIR = $(DST_NO_WATERMARK_IMAGE_DIR)"
	@echo "DST_NO_WATERMARK_IMAGE_FILES = $(DST_NO_WATERMARK_IMAGE_FILES)"
	@echo "LAST_COMMIT_ID = $(LAST_COMMIT_ID)"
	@echo "OUTPUT_DIR = $(OUTPUT_DIR)"
	@echo "SRC_ALL_FILES = $(SRC_ALL_FILES)"
	@echo "SRC_CSS_DIR = $(SRC_CSS_DIR)"
	@echo "SRC_CSS_FILES  = $(SRC_CSS_FILES)"
	@echo "SRC_DELETED_FILES = $(SRC_DELETED_FILES)"
	@echo "SRC_DIR = $(SRC_DIR)"
	@echo "SRC_HTML_DIRS = $(SRC_HTML_DIRS)"
	@echo "SRC_HTML_FILES = $(SRC_HTML_FILES)"
	@echo "SRC_HTML_ROOT_DIR = $(SRC_HTML_ROOT_DIR)"
	@echo "SRC_IMAGE_DIR = $(SRC_IMAGE_DIR)"
	@echo "SRC_IMAGE_FILES = $(SRC_IMAGE_FILES)"
	@echo "SRC_JAVASCRIPT_DIR = $(SRC_JAVASCRIPT_DIR)"
	@echo "SRC_JAVASCRIPT_FILES  = $(SRC_JAVASCRIPT_FILES )"
	@echo "SRC_NO_WATERMARK_IMAGE_DIR = $(SRC_NO_WATERMARK_IMAGE_DIR)"
	@echo "SRC_NO_WATERMARK_IMAGE_FILES = $(SRC_NO_WATERMARK_IMAGE_FILES)"


.PHONY: all
ifdef GITHUB__BUILD
# GitHub builds start with an empty output directory. Build the shared script
# when its manifest or one of the listed source files changed in this commit.
ifneq ($(filter $(SRC_JAVASCRIPT_MANIFEST) $(SRC_JAVASCRIPT_FILES),$(SRC_ALL_FILES)),)
all: $(DST_HTML_ROOT_DIR)/jeh-monolith.js
endif
all: dump images html | $(OUTPUT_DIR)
else
all: dump images html javascript css fonts | $(OUTPUT_DIR)
endif
	@python3 site_hasher.py create_hash_file "${DST_HTML_ROOT_DIR}" "${OUTPUT_DIR}/site_hashes.dat"


.PHONY: deploy
deploy: all
ifdef GITHUB__BUILD
	@python3 github_deploy_to_aws.py "$(SRC_DELETED_FILES)"
else
	@python3 deploy_to_aws.py
endif


.PHONY: images
images: $(DST_IMAGE_FILES) $(DST_NO_WATERMARK_IMAGE_FILES)


.PHONY: html
html: $(DST_HTML_FILES)


.PHONY: javascript
javascript: $(DST_HTML_ROOT_DIR)/jeh-monolith.js $(DST_HTML_ROOT_DIR)/animatron_player.js 


.PHONY: css
css: $(DST_HTML_ROOT_DIR)/jeh-monolith.css


.PHONY: sitemap
sitemap:
	@echo Sitemap is a TODO

.PHONY: fonts
fonts:
	@cp -r $(SRC_DIR)/fonts $(DST_HTML_ROOT_DIR)/fonts


.PHONY: clean_html
clean_html:
	@rm -fr $(DST_HTML_FILES) $(DEP_DIR)


.PHONY: clean_javascript
clean_javascript:
	@rm -fr $(DST_HTML_ROOT_DIR)/jeh-monolith.js


.PHONY: clean_css
clean_css:
	@rm -fr $(DST_HTML_ROOT_DIR)/jeh-monolith.css


.PHONY: clean
clean:
	@rm -fr $(OUTPUT_DIR)


# The JavaScript monolith is supposed to reduce the number of seperate requrest that the browser
# has to make to get all the different JavaScript components required by the pages. It
# consists of a loads of JS files concatenated together and then minified.
#
# Pack the jQuery-dependent site scripts after the other scripts, then append the
# pre-minified Mermaid browser build after UglifyJS has processed the legacy code.
$(DST_HTML_ROOT_DIR)/jeh-monolith.js: $(SRC_JAVASCRIPT_MANIFEST) $(SRC_JAVASCRIPT_FILES) Makefile | $(DST_HTML_ROOT_DIR)
	@echo "Generating $@"
	@set -e; \
	    bundle=$$(mktemp "$@.XXXXXX.js"); \
	    trap 'rm -f "$$bundle"' EXIT; \
	    for file in $(filter-out $(SRC_PREMINIFIED_JAVASCRIPT_FILES) %jeh-tech.js %jeh-tech-canvas.js,$(SRC_JAVASCRIPT_FILES)) \
	                $(filter %jeh-tech.js %jeh-tech-canvas.js,$(SRC_JAVASCRIPT_FILES)); do \
	        echo "   Packing $$file"; \
	        cat "$$file" >> "$$bundle"; \
	    done; \
	    echo "   Minifying..."; \
	    "$$(npm bin)/node-minify" --compressor uglify-es --input "$$bundle" --output "$$bundle"; \
	    for file in $(SRC_PREMINIFIED_JAVASCRIPT_FILES); do \
	        echo "   Packing $$file"; \
	        printf ';\n' >> "$$bundle"; \
	        cat "$$file" >> "$$bundle"; \
	    done; \
	    chmod 644 "$$bundle"; \
	    mv -f "$$bundle" "$@"


$(DST_HTML_ROOT_DIR)/animatron_player.js: $(SRC_HTML_ROOT_DIR)/animatron_player.js
	@cp "$<" "$@"


# The CSS monolith is supposed to reduce the number of seperate requrest that the browser
# has to make to get all the different CSS components required by the pages. It
# consists of a loads of CSS files concatenated together and then minified.
$(DST_HTML_ROOT_DIR)/jeh-monolith.css: $(SRC_CSS_FILES)
	@echo "Generating $@"
	@rm -f "$@"
	@for file in $(SRC_CSS_FILES); do cat "$${file}" >> "$@"; done
	@"$$(npm bin)/node-minify" --compressor cssnano --input "$@" --output "$@" --silence


# Image file make rules
$(foreach image_file,$(SRC_IMAGE_FILES),$(eval $(call generate_images_rules,$(image_file))))
$(foreach image_file,$(SRC_NO_WATERMARK_IMAGE_FILES),$(eval $(call generate_unwatermarked_image_rules,$(image_file))))


# The HTML file build rules. The macro is evaluated for each source HTML file so that a rule
# dest-html: src-html src-html-dep is created.
$(foreach html_dir,$(SRC_HTML_DIRS),$(eval $(call generate_html_rules,$(SRC_HTML_ROOT_DIR),$(html_dir),$(DST_HTML_ROOT_DIR))))


# Make sure output dir exists
$(OUTPUT_DIR):
	mkdir --parents "$(OUTPUT_DIR)"



########################################################################################################################
# DEPENDENCIES
########################################################################################################################

# Include the dependency files. These give a mapping from HTML files to any imported snippets
# If any of the include targets (i.e., the DEP_FILES) were updated by the rules the 
# makefile is reloaded with a cleared db. This is because
#    > GNU make will attempt to rebuild the included makefile. If it is successfully rebuilt, 
#    > GNU make will re-execute itself to read the new version.
#    (See http://make.mad-scientist.net/papers/advanced-auto-dependency-generation/)
# This rebuild should only happen as per normal rules - if the target is older than any
# pre-requisite. The .d's will depend on their .html's, so will be re-generated if a
# .html is newer than them.
#
# Note, we're not using the optimal method the above article suggests but it will do!
# The re-exec of make is not avoided... meh.
#
# Note dependency files must be marked as SECONDARY so that make does not think they are
# normal intermediary files that should be cleaned up at the end of a build.
ifndef GITHUB__BUILD
.SECONDARY: $(DEP_FILES)
-include $(DEP_FILES)
endif

