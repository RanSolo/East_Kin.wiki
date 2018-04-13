## Code Challenge

## Given you’re passed an empty string (no jobs), the result should be an empty sequence.

[![https://gyazo.com/18f0d856ac3a531212e82f60d3d4d764](https://i.gyazo.com/18f0d856ac3a531212e82f60d3d4d764.png)](https://gyazo.com/18f0d856ac3a531212e82f60d3d4d764)

## The result should be a sequence consisting of a single job a.

[![https://gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2](https://i.gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2.png)](https://gyazo.com/17d35e3e37170c5072dc8cb5fcc4baf2)

## The result should be a sequence containing all three jobs abc in no significant order.

[![https://gyazo.com/634204ac0df8358ed6668133cf3a3380](https://i.gyazo.com/634204ac0df8358ed6668133cf3a3380.png)](https://gyazo.com/634204ac0df8358ed6668133cf3a3380)

## The result should be a sequence that positions c before b, containing all three jobs abc.

[![https://gyazo.com/123d8ab929a477473e0905c0fb10787f](https://i.gyazo.com/123d8ab929a477473e0905c0fb10787f.gif)](https://gyazo.com/123d8ab929a477473e0905c0fb10787f)

## The result should be a sequence that positions f before c, c before b, b before e and a before d containing all six jobs abcdef.


## works up until the addition of the last required dependant is added
[![https://gyazo.com/62d5a5a0c0f900e9a57768295d6db457](https://i.gyazo.com/62d5a5a0c0f900e9a57768295d6db457.png)](https://gyazo.com/62d5a5a0c0f900e9a57768295d6db457)
[![https://gyazo.com/70c9d5e3924d9f7c47fa2388c9093165](https://i.gyazo.com/70c9d5e3924d9f7c47fa2388c9093165.gif)](https://gyazo.com/70c9d5e3924d9f7c47fa2388c9093165)

## Below the circular dep. validator is working right above it is not.
## The result should be an error stating that jobs can’t have circular dependencies.

[![https://gyazo.com/46f97daaccb00b9dea55b8f5354f0d95](https://i.gyazo.com/46f97daaccb00b9dea55b8f5354f0d95.png)](https://gyazo.com/46f97daaccb00b9dea55b8f5354f0d95)

## Cannot depend on themselves.

[![https://gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05](https://i.gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05.gif)](https://gyazo.com/f7d3506a7f60c5fd8873d24c4a5acf05)











