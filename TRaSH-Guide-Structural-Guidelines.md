In order for the `trash.py` script to remain as stable as possible between updates to the TRaSH
guides, the following structural guidelines are provided. This document also serves as documentation
on how the python script is implemented currently.

# Definitions

* **Term**<br>
  A phrase that is included in Sonarr release profiles under either the "Preferred", "Must Contain",
  or "Must Not Contain" sections. In the TRaSH guides these are regular expressions.

# Current Parsing Behavior

At the moment, the script parses markdown documents directly. The document is processed line by
line. It searches for information using the following logic:

1. Each header is parsed and its depth (number of `#` characters) is recorded.

   Header names are captured for future use. However, headers with the phrase "Must Contain", "Must
   Not Contain", or "Preferred" are treated in a special way. If any of these are found, it sets a
   flag controlling where any future information is stored in Sonarr.

1. If no special header (as described above) is found, the default state is to always process
   content between headers as if it is under a "Preferred" subheading.

Depending on the results of this search, further logic changes. Each sub section below will describe
how the searching logic behaves for each scenario.

## "Preferred" Search

1. A search is performed for a score. The word "score" (case insensitive) must be followed by a
   number in square brackets. For example:

   > The score is [100]

   If more than one score is present on a single line, only the first is used. For example, the
   score used in the below example is `10`:

   > The score could be [10] or [-10]

1. If we have a score, any terms within one or more fenced code blocks are captured. Fenced code
   blocks are defined as any content between a set of triple backticks (` ``` `). Each line within a
   fenced code block is treated as one term. The previously found score is assigned to each term
   captured in this manner. As an example, consider this markdown:

   ````md
   Each of these gets a score of [100]:

   ```
   term1
   term2
   ```
   ````

   In the above example, a release profile will receive two preferred terms: `term1` with a score of
   100 and `term2` also with a score of 100.

Some gotchas to be aware of:

* If a new score is found after a fenced code block but before a new header, terms continue to be
  captured under the last seen (newest) score.
* Any previously captured score is reset when a new header is reached.
* If a fenced code block of terms appears before the first score is found, those terms are
  discarded/ignored.

## "Must Not Contain" Search

Similar to the preferred search, except this time we do not search for a score. But any terms, one
per line, between fenced code blocks is searched for and placed in the "Must not contain" section of
a release profile.

## "Must Contain" Search

Identical to "Must Not Contain" search, except that found terms are added to the "Must Contain"
section of the release profile.
