[README.md](https://github.com/user-attachments/files/26223558/README.md)
# Fusion Force | Adding more fusions to Balatro

Requires Fusion Jokers mod (https://github.com/wingedcatgirl/Fusion-Jokers)

Currently contains 94+ fusions using Vanilla Jokers! That's a fusion for every single vanilla (non-legendary) Joker!

Cross-Mod content:
- Ortalab has 10+ fusions! (Also artist credit display for the individual cards)
- Extra Credit has 7+ fusions! (The Fusion Force version of Alloy is disabled while this mod is active)
- CardSleeves (Sleeve versions of the decks)
- Partner Force (That mod is built with partners that can become fused partners when used with this mod)
- Tsunami? (Sadly most of the code excludes Tsunami because Splash having so many fusions causes the shop and collection wiggle to go nuts. The Shadow spectral also ignores Splash or else it would generate that a LOT. But this was to avoid causing incompatibility, so the two mods can still be played together!)

## changelog

V1.3.3

### Bugfixes:
Cave Painting no longer crashes on newer versions of Smods.

Midas Touch now updates hand size after discarding too. Before it only checked on blind start, when a hand is played, or a Devil tarot is used.

Bargaining Chips would not increase joker slots right if multiple copies triggered at once.

Fusion Vouchers were only updating stickers when gaining a new joker or fusing. This was fine until it became an issue again as to which of two cards was selected for fusing. So now also runs a check after each hand.

Skipper no longer shows money gain twice on skipping.

Scratch should stop giving negatives when above $8.

Geode Joker now updates Chips amount on hover over.


### Balance:
Minotaur fusion buffed to start with 4x chips instead of 2x. Now there's actually an instant improvement from regular Bull.

Torus fusion Xmult nerfed from X1.5 back to X1 as the change to include "all planets used this run", is already a big enough increase in most cases.

Bargaining Chips nerfed to no longer get stronger with stake completion. 6 blinds seems like the right amount afterall.

Cut & Pasted Joker's Mult gain removed, instead it gets +1 starting Xmult to it's Stencil ability. Also readded the bug that made it trigger once even on five card hands.

Alloy Joker buffed to still use the effects of Steel Joker and Golden Ticket. Given that its Alloy effect was relegated to a non-fusion card in the Extra-Credit mod, I finally give in that it is perhaps too weak for it to only have that as a fusion.

Greener Joker heavily nerfed from +5 to +1. It is already pretty easy to get +4 mult each hand with this fusion.

Power Pop's extra tags effected by Blueprint now.

Aristocrats ability totally remade to feel more like Baron to ensure that it's still good when paired with mime.

Horizontal Joker's Xmult nerfed to X0.5 instead of X1 per joker, but now it correctly starts at X1 so that one-card hands can still get some benefit.


### Other:
Fusion Partners no longer included. Instead get the Partners Force mod which adds more partners, several of which have Fusion Force compatibility.

Hitchhiker now has art thanks to Inkyst.

Four Inch Gap art and hover-over effect changed to use a redrawn squished image.


### Added Content:
- Fusions: VJoker, After-School Club, Devil's Contract, Sign Language, High Noon

- Triple Fusions: Space Station

- Other: Poxy Deck, Poxy Sleeve

### Remaining Bugs:
The fusion vouchers do not correct the joker sell value when rental is removed, and they dont update sticker status instantly. Rewards Card can be slightly abused by buying things before it updates its values. Card Collection says "+1 Joker" even when it gives +2. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused.
