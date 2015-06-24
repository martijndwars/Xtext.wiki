# Pipeline
This document describes the phases that an Xtext program goes through when converting it to Xtext.

## Phase 0: Pre-process Xtext
- Remove injections (i.e. ParserRule that results in only a keyword). Replace all references to the ParserRule by the keyword ad remove the ParserRule itself. This won't do any harm and it will make it possible to process dirty languages such as Alloy.

## Phase 1: Xtext to intermediate Xtext
- Expand rules
 - Expand optional rules into two rules: one without the optional and one with the optional as mandatory part
 - Expand each alternative into a separate rule without alternative

## Phase 2
- 

## Phase 3
- 

## Phase 4: intermediate Xtext to SDF
- Turn 'ugly Xtext' into 'beautiful SDF'
 - Add associativity rules while doing so

# Not yet documented..
- Document when priorities are extracted
- Document when actions are added
- Document everything else