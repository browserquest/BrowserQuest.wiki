[client/js/npc.js](https://github.com/browserquest/BrowserQuest/blob/master/client/js/npc.js) defines the Npc class, which uses the NpcTalk array that stores for each character the sequence of sentences it is supposed to produce to players.

The Npc class extends class [Character](https://github.com/browserquest/BrowserQuest/blob/master/client/js/character.js)

## Properties
* `NpcTalk`: Each talking npc is associated to a cell in the array, its content is an array with the sentences to produce in the order in which they are to utter them.

## Methods
* `init`: initialises the npc;
* `talk`: displays the next sentence associated to the character in the NpcTalk table.

## Conditional talk
_(see [scientist](https://github.com/browserquest/BrowserQuest/blob/master/client/js/npc.js#L66) for an example)_

Discourse can [now](5ac5368c4b6217b2e0ecb0950846a823d46338fe) be circonstancial. The default mechanism is providing an array of sentences. For more elaborate speech :
```JavaScript
[
  {"text":[/*sentences*/]},
  {"condition": function(game){return true},
   "text":[/*sentences*/]},
  {"condition": function(game){return false},
   "text":[/*sentences*/]}
]
```
* Each object (except the first, default discussion) has a `"condition"` property (`function(game)` → `boolean`) which decides when to use this discussion and a `"text"` property, which contain the array of lines of the conversation (`[/*sentences*/]`).
* `name` as the name of the user in npc dialogs

## Potential improvements
* It could also be modified to provide multilingual support.