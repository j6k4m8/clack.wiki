## Proposal

Different token types should have different audio "texture." A texture can be created through a few different means:

* Different pitch
* Different harmonics/formants
* Accompanying frequencies, including different colors of noise

## Tokens

Tokens should be "textured" according to a consistent grammar, but the assigned texture should be user-configurable, like how a user configures the colors of their syntax highlighter. 

One simple approach is to use an existing tool like [tree-sitter](https://tree-sitter.github.io/tree-sitter/syntax-highlighting) to generate "highlight names" for tokens, and color according to those classes.

## Generating audio

Critically, the sound of a token needs to be reproducible, so seeds for randomness (i.e., accompanying noise) should be a function of the token itself.

Audio speech should be generated with a heuristic-based (i.e., non-neural) TTS, to avoid variance in token pronunciation based upon its linguistic context.