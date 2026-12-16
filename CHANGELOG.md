# Changelog
All notable changes to the `tagpdf` package since the
2021-04-22 will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
this project uses date-based 'snapshot' version identifiers.

## [Unreleased]

### Fixed 
 - faulty parent-child warnings from `\tag_mc_begin_pop:n{}` with artifacts
 
## [2026-12-14]
Version 1.0k
### Fixed
 - handling of css-list key
 - error message if para counts are wrong
 - attribute class of header/footer
 - escaping of raw key in luatex, issue #154
 - use of unset variable, issue #153
 - `\pdffakespace` inserted a break point in lualatex
 - `\pdffakespace` errored in dvi-mode, tagging/1760
 
### Changed
 - deactivate `\tagpdfsetup` if tagging is suspended, tagging/1762  
 
## [2026-11-15]
Version 1.0j
### Changed
 - use a fix uri for the user name space instead of random numbers.
 - do not embed the css-files if the A-standard does not allow that tagging/1676

### Fixed
 - check for a missing tag didn't work properly
 - wrong variable name with `\tag_mc_new_stream:n`, issue #152
   
## [2026-10-29]
Version 1.0i
### Fixed
  - used different identifier in pre_shipout_filter callback to avoid warning in LaTeX 2026-11-01 (tagpdf-mc-luacode.dtx)

## [2026-10-08]
Version 1.0h

### Added 
 - keywords `alt` and `title` to `\tag_struct_gput:nnn`

## [2026-08-21]
Version 1.0f

### Added 
  - structure key `attribute*`, `attribute-unnamed`, `attribute-unnamed*`
  - \tag_if_tag_known:nn
  - added role/new-NS
  - \tag_set_split:NNn, \tag_gset_split:NNn to split up tag/NS pairs faster.
  - \tag_if_NS_known:n
  
### Changed
  - `attribute` key now can be used more than once and then appends attributes.
  
  - `\pdffakespace` in lualatex does nothing when used in vertical mode, issue #137
        
## [2026-08-21]
Version 1.0e

### Added

  - \tag_struct_recordtarget:
  - \tag_if_tag_known:n 
  - key role/new-attribute*
  - \tag_struct_map_function:N
  - \tag_get:nN (with keywords struct_tag and struct_num)
  - \tag_get:nnN (with keyword struct_C)
  - \tag_if_struct_exist:nTF
  - \tag_attr_new:nn
 
### Changed
 - adapted para-count message to new names in latex-dev  
  
## [2026-07-25]
Version 1.0d

### Fixed
  - (tagpdf-backend) softhyphen=artifact has no effect for T1 fonts (https://github.com/latex3/tagpdf/issues/138)
  - (tagpdf-backend) real space code of lualatex errors if the space is directly at the begin of the document, https://github.com/latex3/tagging-project/issues/1494
   - some expl3 syntax (as found with explcheck)
   
## [2026-05-17]
Version 1.0c

### Fixed
	- really undefine internal LastPage label before reading the aux-file, latex3/tagging-project#959

## [2026-04-24]
Version 1.0b

### Fixed
	- use symbolic name for link
	- code documentation had no section titles and was untagged

### Added
	- key word `ref_dest_parent` for the `\tag_struct_gput:nnn` command


## [2026-04-11]
Version 1.0a

### Changed
   - deprecated the command `\tagtool`/`\tag_tool:n`
   - code clean up in tagpdf-user (e.g. removed old para-socket plug definitions that have been move to lttagging.)
   
## [2026-03-19]
Version 0.99z
### Added
  - container for untagged links in luatex. See issue https://github.com/josephwright/ltx-talk/issues/165
  - \tag_if_in:nTF
  
### Fixed
  - Artifacts where added to StructTreeRoot instead of Document   
  
## [2026-01-29]
Version 0.99y
### Changed 
	* hyphens from hyphenation are now marked with an Artifact if tagging is active, and 
	no longer uses the U+00AD glyph by default, this resolves tagging issue #967.
	* active/softhyphen key has now more options.
	* parent-child rules for 2.0 adapted to upcoming changes in ISO 32005 + Best Practice guide for math

## [2026-01-12]
Version 0.99x
### Fixed 
  - space chars lost at line breaks, tagging issue #1102
### Changed
  - check if PDF version has been changed and error if needed, pdfresources issue 112 

## [2025-10-30]
Version 0.99w

### Changed
  - prepare use of symbolic structure names for paragraphs.
  - use tagging sockets in links

### Fixed
  - space code error with preloaded fonts, issue #126, tagging issue #159  
    
## [2025-10-02]
Version 0.99v
### Fixed
    - undefine internal LastPage label, tagging issue 959
    - documentation clean-up
    - removed unneeded csname in tagpdf-struct to reduce memory usage
    
## [2025-07-16]
Version 0.99t
### Fixed 
	- link error with luatex, issue #120

### Changed
	- use new block code in documentation
	- updated some examples

## [2025-06-27]
Version 0.99s
### Fixed
 - links not in a Link or Reference structure should not create an OBJR (lua only)
 - Artifact should be mapped to Private in PDF 1.7
 - parent-child-check=atend didn't detect misplaced real content.
 - catcode table in lua code for parent-child-checks

### Added 
 - experimental header tagging (page/tag-header-footer) (tagging-project issue #928)
 
## [2025-06-25]
Version 0.99r
### Added
 - experimental support for Lang keys on MC (not spec conform but works in acrobat)

### Changed
 - links split over a line or a page now create with luatex an OBJR for all annotations (with the help of the lualinksplit code in the pdfmanagement). This improves ua-2 compatibility.
 - cleaned up some outdated code
 - files attached with attach-css and related keys are added now to the catalog
   to allow compatibility with PDF/A-3.
 
## [2025-05-16]
Version 0.99q
### Changed
 - improve speed with lualatex
 - more experimental support files for verbatim tagging.
 - parent-child-rule of mtext to allow text and links inside.
 - improve parent-child rule tests for Part, Div and Nonstruct
 - better rolemapping messages (issue #112)
 - store structure number of parent instead of object reference
 - add parent-child-check key to suppress parent-child checks.
 - add option for luatex to do parent-child checks at the end.
 - support for tagging of gotor links
  
### Fixed
 - mime type of files added with the mathml key to structures. 

## [2025-03-26]
Version 0.99p
### Added
 - keyword attribute to \tag_struct_gput:nnn for graphic tagging.
 - experimental support file for verbatim tagging.

## [2025-03-05] 
Version 0.99o
### Added
 - Default CSS style definition for derivation to html.
 - keys attach-css, css-list, css-list-add, css-list-remove to configure
   the CSS style definitions

## [2025-02-23]
Version 0.99n

### Added
 - root-supplemental-file key to embed css and html files.
 
## [2025-02-17]
Version 0.99m

### Changed
 - remove genericmode option for luatex.
 - removed fallback code for delayedshipout
 - removed code related to now unused kernel hooks
### Added
 
 - phoneme key for `\tagstructbegin`.
 
## [2025-01-10]
Version 0.99l
### Changed
 - allow Sub as child of Code (spec change)
 - change name of LaTeX namespace (remove year)
 - allow to change the URI-ID of the user namespace

## [2024-12-04]
Version 0.99k
### Added
 - user lua functions ltx.tag.get_struct_num(), ltx.tag.get_struct_counter(), ltx.tag.get_struct_num_next()

## [2024-11-22]
Version 0.99j

### Changed
 - allow \tag_if_active: to be defined in the kernel, (latex2e issue#1558)

## [2024-11-19]
Version 0.99i

### Fixed
 - \tag_socket_use:nnn looses second argument when tagging is suspended.
 
## [2024-11-18]
Version 0.99h
### Added
 - \tag_mc_add_missing_to_stream:Nn, \tag_mc_new_stream:n as public function for multicol.

## [2024-10-27]
Version 0.99g
### Fixed
 - corrected a few temp variables
 
### Changed
 - make para-sockets optional so that they can move to lttagging.
 
### Added
 - \tag_socket_use:nnn, adapted \UseTaggingSocket, added support for 
   \UseExpandableTaggingSocket in preparation for the next LaTeX release

## [2024-09-16]
Version 0.99f
### Added 

 - a structure key `firstkid` that adds a structure as first kid of its parent.
 - `\tag_suspend:n` and `\tag_resume:n`. 
    

## [2024-09-11]
Version 0.99e

### Changed
 - \tag_stop:n and \tag_start:n no longer expand key in debug mode.
 - speed up the creation of Ref keys, extended \tag_struct_gput:nnn
 - removed outdated commands
   
## [2024-08-02]
Version 0.99d

### Added
 - a key `activate/softhyphen` and related code to use soft hyphens for hyphenation
   if supported by the font (luamode only).

## [2024-06-20]
Version 0.99c

### Fixed
 - loop with xelatex https://github.com/latex3/tagging-project/issues/86
 - improved detection if a class supports \chapter for ltugboat.

## [2024-04-12]
Version 0.99b
### Added
 - \tag_spacechar_on:, \tag_spacechar_off: to locally switch off 
   the real space chars.  

### Fixed
 - spacechar in floats on the first page   
 
### Changed
 - object handling if new l3kernel is detected 

## [2024-03-27]
Version 0.99a
### Fixed
 - correct backend command name

## [2024-03-25]
Version 0.98z
### Added 
 - statistic and benchmark at the end of the run.
 - text/lang key to change the language of structures.
 
### Changed
 - speed up writing of StructElems 
 
### Fixed
 - recording of used attributes. 
 - debug/structures showed sometimes wrong parent structure 

## [2024-02-29]
Version 0.98x
### Added
 - structure destination is added OpenAction if present
 - new `viewer/startstructure` key to setup the OpenAction structure.

### Fixed
 - missing structparent value if page is empty in lua-mode
 
## [2024-02-22]
Version 0.98w
### Changed
 - various keys have been renamed and the old keys deprecated. A full list can be found in the documentation.
 - speed gain for large documents by using linked properties

### Fixed
 - missing slashes in dvilualatex backend, issue #96
 - lua error with large object numbers, issue #97
 - existence tests for unknown props (issue latex3/latex3#1455)
 
### Added
 - role/map-tags key 
  
## [2024-02-04]
Version 0.98v

### Fixed
 - some rolemap entries in the pdf 2.0 fallback were wrong.
 - corrected fallback rolemap if a book class is used.
 
### Changed
 - removed the experimental name space latex-inline. It is unused. 

## [2024-02-02]
Version 0.98u

### Changed
 - the para/begin and para/end hook now use sockets and properly support the block 
   code in latex-lab.
 - the structure number of the current para-main structure is stored to allow 
   manipulations of the structure.
   
## [2024-01-26]
Version 0.98t

### Changed 
 - add RoleMap also with pdf 2.0 to improve compatibility to 1.7-processor
 - add option 'mathml-tags' to add mathml to this fallback RoleMap  

## [2024-01-19]
Version 0.98s

### Fixed
 - do not use keyword 'null' with luatex if there is no Kid.
 - font of real space chars in luatex after penalties, issue #72.
 - counter in OBJR code didn't follow structure counter.
 - documentation errors (issues #90, #91, #92)
 
### Added
 - support for attribute-class in paragraphs in the block code. 

## [2023-12-18]
Version 0.98r

### Added 
  - support for tagging-sockets 
  - /Desc key to AF-files added with the texsource and mathml keys.
  
### Changed
 - ignore AFref, AFinline-key with empty value.
 - Documentation changes
 - move para bool to tagpdf-base
 - \tag_stop:/\tag_start: keep tracking of nesting with a counter. 
 
### Fixed
 - test for structure end if tagging has been stopped.
 
### Removed 
 - \tag_stop_group_begin: and \tag_stop_group_end:
 
## [2023-11-19]
Version: 0.98q

### Fixed
 - removed l3ref-tmp.sty was still loaded

## [2023-11-17]
Version: 0.98p

### Changed
 - AF key now expands its argument
 - \tagstop etc now stops also the para-counter (to fix tagging-project issue #34)
  
### Added
 - AFref and mathml key
 - wrapper for para counter

## [2023-11-13]
Version: 0.98o

### Fixed
 - added missing variant still needed by graphic code.

## [2023-11-10]
Version: 0.98n

### Changed
 - all commands use now e-types

### Fixed
 - deprecation error from \seq_set_map_x:

## [2023-10-27]
Version: 0.98m

### Changed
 - use new LaTeX properties if available
 - change name of label to avoid problems with active underscore.
 - start to move x-type functions to e-type functions
 
### Fixed
 - debugging code for structures didn't correctly reflect later changes  
 
## [2023-08-30]
Version: 0.98l

### Changed
- use in generic mode the shipout keyword of \special/\pdfliteral if available

### Added
- \ShowTagging{debug/structures}

## [2023-08-04]
Version: 0.98k

### Changed

- adapted parent-child rule to new ISO 32005
- prepare for changes in the footnote code in latex-lab
- improved compatibility with dvilualatex.


## 2023-07-08
Version: 0.98j

### Changed
 - parent-child message
 
## 2023-06-14
Version: 0.98i
 
### Added
 - lua backend: added function to update attributes in a box.
 - new keywords struct `struct_abs` and `mc_abs` for `\tag_get:n`.
 - \tag_if_box_tagged:N to allow to test if stored boxes have tags.
 - \tag_mc_box_reset:N to reset the attributes in a box (lua mode).
 - a definition for \newlabeldata is provided in the aux-file to ease
   switch between tagged and untagged documents.
   
### Fixed
 - tagging of header/footer if fancyhdr is used: tagging is now correctly stopped. 
  
  
## 2023-06-06
Version: 0.98h

### Fixed
 - orphaned structures without parents are now turned into artifacts.
 - the namespace was not correctly restored after the end of a structure

## 2023-05-16
Version: 0.98g
 
### Changed
 - issue tree-mcid-index-wrong message only once 
   (https://github.com/latex3/latex2e/discussions/1010)
 - add line number to parent-child messages 
   (https://github.com/latex3/latex2e/discussions/1010)  
 - Document structure is always added.  

### Fixed
 - slow down because of an unneeded prop issue #75 
 - activate couldn't be used twice

## [2023-04-24]
Version: 0.98f
 
### Changed 
 - alt and actualtext: test if the value is empty and then do nothing.
 
### Fixed
 - Structure Element "Artifact" doesn't exist in pdf1.7, it is now mapped to NonStruct.
 - parent-child test didn't work if structure was moved with the parent key.
 
## [2023-03-07]
Version: 0.98e
 
### Changed 
 - the automatic paratagging uses now a two-level structure tpara/P
 
### Added
 - \tag_struct_end:n for better debugging 
 

## [2023-02-15]  
Version: 0.98d
 
### Fixed 
 - missing space in luatex, issue #66  

### Added
 - key texsource, a variant of AFinline-o, which creates an associated file
   with extension tex, mimetype application/x-tex, and AFRelationship Source.
 - First draft of \tag_tool:n, \tagtool: a generic interface for tagging related tasks.   
   

## [2023-01-30] 
Version: 0.98c
 
### Added 
 - \tag_check_child:nnTF to test if a tag is allowed as child.
 
### Fixed
 - empty attributes gave faulty PDF  

## [2023-01-24} 
Version: 0.98b
 
### Fixed
 - missing argument declarations in tagpdf-base, issue #65
 
### Added 
 - IDtree and option to retrieve the ID 

## [2022-12-28]
Version: 0.98a
 
### Fixed
 - parent-child test for NonStruct, Part, Div
 - tagging of sectioning in the documentation

## [2022-12-22] 

### Added 
 - started with dedicated latex name spaces
 - namespaces definitions have been externalized and are now read from files.   
 - rules to check if a tag is allowed as child in the current structure. If not allow
   a warning is issued, more messages can be activated with log=v. 
 - The data for namespaces and rules are in a new module, tagpdf-data.dtx.
 
### Changed 
 -  adding a new tag with add-new-tag now requires that the target role is 
    defined. Unknown roles error. 
 -  RoleMap object is no longer written in PDF 2.0 as it uses namespaces
 -  in pdf < 2.0 rolemaps are resolved to the PDF standard.   
 -  Structure destinations are used in PDF < 2.0 too -- they don't harm and
    can improve html export.
 -  \tagmcbegin no longer requires to use the tag key: the value from the surrounding
    structure will be used.   
 
## [2022-08-24]

### Fixed
 - title handling was faulty

### Changed 
 - internal adaptions to changes in l3backend 


## [2022-08-06]

### Fixed
 - \tag_get:n{struct_num} works now correctly in nested structures, and
   can be used if only tagpdf-base has been loaded.

### Changed
 - ref key can be used more than once and collect the values
 - alttext key has been renamed to alt, the older name is provided as alias
 - faster processing by avoiding type look up in pdftex and luatex
 - more commands are now provided by tagpdf-base.sty

### Added
 - \tag_struct_object_ref:n to reference the object ref of a structure.
 - a key parent to allow structures to choose their parent structure.
 - setup option paratag, which allows to change the tag name used for the
   automatically tagged paragraphs.
 - \tag_start:, \tag_stop:n and \tag_start:n to stop and start tagging for
   example in trial typesetting.
  

## [2022-05-29]

### Fixed
 - missing /Pg in /OBJR object (issue #53)
 - a hook was undeclared which didn't close the last structure.
 - interwordspace key not defined for all engines (issue #54)

### Changed
 - structure number is updated also in base
 - allow to access the current structure number

## [2022-05-11]

### Changed
 - attribute names are now passed through \pdf_name_from_unicode_e:n. This means slashes
   and spaces are allowed in the name.

### Added
  - \tag_stop: as companion to \tag_stop_group_begin:
  - tagpdf-base.sty with no-op versions of the main commands.

## [2022-01-13]

### Added

  - key `root-AF` which allows to add associated files to StructTreeRoot
  - support for structure destination. They will be added automatically
    if the engine supports them and the pdf version is 2.0 (unless they are actively suppressed).

### Fixed

 - Value of /AF should be an array
 - setting the meta key activate-all to false didn't work

### Removed
 - `\tagpdfifluatexT`, `\tagpdfifluatexTF`, `\tagpdfifpdftexT`.
    Use iftex or the expl3 commands instead.

## [2021-08-28]

### Added
 - code to close/reopen mc-chunks with pdftex over page breaks
 - header and footer are artifacts by default
 - mc-commands issue now marks to support paratagging with pdftex
 - commands to finish streams in pdftex
 - artifact accepts now also pagination/footer and pagination/header as value.
 - added a check with error if the begin and end para hooks don't match.

### Fixed
 - numbering in paratagging-show

### Removed
 - keys alttext-o and actualtext-o, the keys alttext and actualtext will now expand the
 value once.

## [2021-07-03]
### Fixed
 - undeclared variable, issue #609 in latex2e

## [2021-06-29]
### Changed
 - |\tag_finish_structure:| is no longer a public command.
 - lua mc-attributes are now global again
 - |\tagmcbegin| and |\tagmcend| not longer ignore/remove spaces.
 - space code has been separated and can be used without active tagging
 - code has been reviewed and documented, many internal corrections.
 - code is now in mostly one sty (with the exception of the mc-code)

### Removed
 - |check-tags| key. This is now done with the log-level.
 - |global-mc| key. No longer needed as attributes are global again.
 - user command  |\tagpdfget|, probably unneeded.

### Added
 - key |activate| which opens the main structure
 - |\ShowTagging| command for debugging.
 - code documentation

## [2021-06-14]
### Added
 - commands to add annotations to a structure
 - \tag_if_active: added

## [2021-05-14]
### Changed
 - \tagmcend no longer issues an \unskip in vertical mode. This disturbed
   to often spacing in unwanted places.
 - key `add-new-tag` has been extended to support the PDF 2.0 name spaces
 - key `tag` of \tagpdfstructbegin has been extended to support the
   PDF 2.0 name spaces

### Added
 - Support for PDF 2.0 name spaces.
 - keys paratagging and paratagging-show for automatic tagging of paragraphs,
   commands \tagpdfparaOn and \tagpdfparaOff to disable the automatic tagging.
   This requires a current latex-dev
 - The code to tag links has been moved from the documentation to the main
   package. Links are now tagged automatically (if hyperref or the commands
   from l3pdfannot are used). This requires a current latex-dev.
 - added commands \tag_mc_end_push: and \tag_mc_begin_pop:n which allow to "interrupt"
   a mc-chunk to insert some sub structure by moving the current tag onto a stack.
   This is for example used by the links.
 - a key |global-mc|. With  it in luamode the mc attributes are set globally.
   This allows to test the differences between both approaches.
