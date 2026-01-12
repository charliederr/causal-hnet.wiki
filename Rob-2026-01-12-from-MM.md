Claude seems to think that our respective commits don’t conflict, so shouldn’t be any problem. We need to get to the bottom of the conceptual differences though, or something is going to clash at some point.

My impression is that Ben’s thread, that you are following, focused on whether words had similar relationships with other words in a sentence. And defined a unit based on two words having similar such relationships. So it is word based. You look at the relationships of all the words separately, and group them based on their separate relationships.

Whereas I’m:

Working with top down pairwise partitions of sentences.
Looking not only at relationships with other words in a sentence, but across all sentences known in the language.
Keep longer units not where their individual constituent (word) elements have similar distributional behaviour, but where as a whole the longer unit can be substituted with many other units.
So there are quite a few conceptual differences there. I don’t only compare distributional energies (and group elements based on them), I consider substitutions based on those distributional energies. And my context distribution also has substitutions.

So three things vary: a top level partition into elements, the expansion of top level elements by substitution based on the context, and an expansion of contexts by substitution based on the element! All happening at the same time. So a lot of elements to vary to minimize the energy, interacting at the same time.

What I think I now understand, from Claude’s initial interpretation of your code, is that your code, following Ben, originally took a pair like “go out”, and grouped them based on the fact that as separate words they tend to have a similar distributional relationship with other words in a sentence.

Which seems weak to me. “Go out” (which has two distinct meanings of “leave” and “date”, is not a unit because “go” and “out” have similar meanings.

By contrast, I don’t look at words. I split the sentence top down. And the top down split with “go out” is scored not based on the behaviour of its constitent words, but its behaviour as a whole. Both with all contexts in the language, and elements that can be substituted for it, based on those contexts.

