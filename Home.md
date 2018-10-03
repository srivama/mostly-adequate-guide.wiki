# Initial findings

<link to the latest Travis build of your fork>
https://travis-ci.org/srivama/mostly-adequate-guide/builds/436602841

<link to the generated .coafile on https://clbin.com>
https://clbin.com/kh3NE

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, LineCountBear,coalaBear
| .yml  | YAMLLintBear, SpaceConsistencyBear, KeywordBear, LineLengthBear
| .md   | SpaceConsistencyBear, MarkdownBear, KeywordBear, LineLengthBear
| .html | SpaceConsistencyBear, BootLintBear, HTMLLintBear, KeywordBear, LineLengthBear
| .js   | JSComplexityBear, JSHintBear
| .css  | SpaceConsistencyBear, CSSLintBear
| .json | SpaceConsistencyBear, JSONFormatBear, KeywordBear, LineLengthBear
| .perl | SpaceConsistencyBear, KeywordBear, LineLengthBear, PerlCriticBear
| etc   |

Which file types are not supported?

<file extensions from your first build which coala-quickstart ignored>
None

Which file types had errors? ...

## Errors

<paste the sections of the build log which shows the types of linting issues>

FAQ.md
|  59| 6](https://github.com/MostlyAdequate/mostly-adequate-guide/blob/master/ch6.md)â€¢whichâ€¢presentsâ€¢a
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://github.com/MostlyAdequate/mostly-adequate-guide/blob/master/ch6.md (HTTP Error: 404)

exercises/test-utils.js
|  98| â€¢â€¢â€¢â€¢â€¢â€¢â€¢â€¢[`ch${chapter}`]:â€¢`mochaâ€¢test/ch${chapter}.js`,
|    | [MAJOR] JSHintBear:
|    | Unrecoverable syntax error. (60% scanned).


sans-whitespace.diff
https://clbin.com/86JvX

with-whitespace.diff
https://clbin.com/zi5dB

