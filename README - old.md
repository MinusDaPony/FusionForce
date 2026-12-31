## changelog

V1.3.2c

Bugfixes:
Easter Egg now applies Tarot bonus to Hermit and Temperence in booster packs.
Rewards Card no longer conflicts with other debt jokers, but still has a delayed update requiring hover over.
Soothsayer was spawning too many planets at end of round, now fixed.
Paranormal Joker's upgrade text will no longer appear multiple times when blueprinted.
Cactus Juice no longer spawns extra cards if you have Two-Heads.
Shadow can no longer be used on jokers that are already negative when using it's Minus Deck effect.
Suitable partner no longer crashes when used unboosted.
(b) No longer requires Amulet/Talisman.
(c) Fixed backwards values on Melancholy Joker

Balance:
All fusions are now $2 more expensive to match closer to the original mod's prices, and for general balance.
Skipper gives half as much XMult from sell value. Fused jokers have such high sell costs that it was making Skipper too strong.
Energy Drink now takes on the chips from Icecream to make it a fusion worth getting even if you aren't using a straight build.
Kintsugi now scores XMult in two separate amounts as a small buff.
Paranormal Joker gives half as much XMult for used Spectrals.
Art Heist (Ortalab) nerfed to now have a scaling required amount of consumables as it was getting out of hand.
Lich (Ortalab) remade to help with a bug. Didn't even help. Oops. New effect is regular Grave Digger that is worth selling in a boss blind.

other:
Gold fusions are no longer on by default.
Extortion renamed to Price Gouging and given new art.
Onwards partner now displays +Chips the same way Flag Bearer displays +mult, by adding the discards into the amount.
Stew and Dumplings renamed to Perpetual Stew.

Fusions: Banana Bunch, Peak Performance, Hitchhiker, Gold Miner, Theatre, You Don't Know Joker, Horizontal Joker

Extra Credit Fusions: Art Heist, Electrum Joker, Blast Furnace, Orange Card, String Theory, Flag Carrier, Blue Planet

Partners: Hexxed, Cull, Squeeze

Remaining Bugs:
The fusion vouchers do not correct the joker sell value when rental is removed, and they dont update sticker status instantly. Divine Partner can on rare occasion refund $1 on rerolls after buying a free planet. Onward Partner cannot display a message to show it lost Chips, any attempt to make it do so gives nonsense "card = nil" crashes. Rewards Card can be slightly abused by buying things before it updates its values. Bargaining Chips doesn't show confirmation message of the blind being counted. Card Collection says "+1 Joker" even when it gives +2. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused.

V1.3.1

Bugfixes:
It took until now for me to realize that `= {}` and `= nil` are NOT the same thing. That's why Magnetize was causing crashes.
Suitable price not updating quickly enough fixed.
Shadowman now works within booster packs.
Voucher code reworked as they seemed to have stopped working to remove stickers at some point.
Ratio Road now correctly displays the Xmult it gives and the amount of Enhanced cards needed.

Balance:
Gold Fusions can now be disabled in the config.
Two Heads has been restored to an older version that is now worth using even when you don't have any other fused cards.
Nice has been buffed to have it's 1/9 chance now give a booster pack tag instead of a random card.
Shadowman now changes effect if you get an extra.
Hybrid Fusion no longer gives Mult or destroys cards, it instead creates a random card and adds it to your hand face down if you play more than 3 on your first turn.
Cut and Paste Joker might have been giving 1 retrigger even when using a full hand, this has been changed to give no retriggers in that situation to fit it's description, as was always intended.
Moorstone renamed to Geode Joker and given new art.
Straight Man art redone.

Fusions: Millstone, Fortified Joker, Easter Egg, Missing Poster, Extortion, Taurus, Torus, Full of Stars, Circus Tickets, Comeback, Colour Guard, The Aristocrats, Cactus Juice, Golden Bantam, Half & Half Joker, Molotov Cocktail

Triple Fusions: Midas Joker

Partners: Divine, Build, Hydra

Gold Fusions: Two Heads, Cactus Juice

Legendary Fusions: Poxy

Remaining Bugs:
The vouchers do not correct the joker value when rental is removed, and they dont update sticker status instantly. Divine Partner can on rare occasion refund $1 on rerolls after buying a free planet. Onward Partner cannot display a message to show it lost Chips, any attempt to make it do so gives nonsense "card = nil" crashes. Rewards Card probably negates other debt based jokers. Bargaining Chips doesn't show confirmation message of the blind being counted. Card Collection says "+1 Joker" even when it gives +2. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused.


V1.3.0

The Partners crossmod update! Partners will now treat fused jokers as their components when it comes to the link bonus. This applies to the base Fusion Jokers mod fusions too (and Tsunami fusions!). Updated several joker descriptions to make them clearer. Serial killer extremely nerfed. Master's Degree no longer makes *enhanced* aces, and now adds seals to scored aces. Soothsayer reported to not work on booster packs even though it's coded to, so updated code (And fixed issue where it was not being triggered by Two-Heads). Fixed Solar Flare Joker using some real jank outdated code that was not properly getting higher probabability benefits. Fixed Midas Touch not giving extra hand size when copied. Altered the randomness of Black Soul. Tweaked Minus Deck and Sleeve to give vouchers instead of money.

Added Fusions: Hybrid Fusion, [Lighthouse and Card Shark, if Tsunami is not already running]

Added Partners: Offer, Shh!, Neigh, Prizes, Suitable, Magnetic, Touch, Shrink, Teamwork, Nice, Lucky Break, Front, Fistbump, Indecision, Forget, Onward, Emote

Added gold fusions: Serial Killer

Known bugs: Onward Partner cannot display a message to show it lost Chips, any attempt to make it do so gives nonsense "card = nil" crashes. Rewards Card probably negates other debt based jokers. Bargaining Chips doesn't show confirmation message of the blind being counted. Card Collection says "+1 Joker" even when it gives +2. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused.

V1.2.1

Shadowman compatibility with Fusion Jokers restored. I'm a dummy.

V1.2.0

Merged with the Ortalab Fusion Virtues mod. Added attributes to all jokers. Fixed 4 triple fusions not listing how much money they give properly. Clarified Shadowman ability. Fixed Shadowman crashing if you had fusions from other mods. Fixed FusionJokers fusions not working right in cases of wiggling and the Shadow Spectral. Fixed a long overdue bug in Power Pop, remaking most of the code, so now it no longer can trigger outside of the game it's fused in. Fixed bug where Prosopagnosia was just simply not making cards act as face cards as intended, no idea when this code stopped working.

Added Fusions: Gargoyle, Ratio Road, Ransom Note, Unlucky Cat, Sand Joker, Assassin

Added Ortalab Fusions: Diamond Demon, Heart Mimic, Spade Slime, Club Zombie, Blinded By Science, Dangerous Duo, Insider Trader Joker, Physicist, Art Heist, Perfidy, Necromancer

Known bugs: Rewards Card probably negates other debt based jokers. Bargaining Chips doesn't show confirmation message of the blind being counted. Card Collection says "+1 Joker" even when it gives +2. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused.

V1.1.3

Potato added to team. Fusion components that can be used for more than one fusion that you currently have will no longer have a flickering fuse price, instead showing no button at all. The ??cost greyed-out fusion button no longer shows up at all times when a fusable joker is selected. This change is because of just how many jokers can be fused now, so it's not needed. Shop jokers now wiggle when you have a joker that can fuse with them. The collection now wiggles jokers that can be fused with the ones you're holding, for those that need the extra more specific help finding the joker they need. This behavior is not used for Splash fusions from Tsunami. Temporary sell value fix has been removed as the base fusion mod now fixes this.
Scratch buffed to a 2/8 chance. Cave Painting code changed to favor suits in your deck.

Added Extras: Shadow (This Spectral lets you get the fusion components you need), Fusion Vouchers (Reduces prices of fusing), Minus Deck, Minus Sleeve

Added Fusions: Smurf Joker, Fused Joker, RGB Joker, Card Collection, Chancer, Sticker Joker, Golden Calf, Vain Joker, Fruity Joker, Twotwo Joker, The Straight Man, Flushed Joker, Shadowman

Added gold fusions: Golden Calf

Known bugs: Rewards Card probably negates other debt based jokers. Bargaining Chips doesn't show confirmation message of the blind being counted. Card Collection says "+1 Joker" even when it gives +2. If a joker has a fusion in Fusion Jokers AND Fusion Force then it does not display the one for Jusion Jokers properly, not wiggling and also not working with Shadow anymore. Having 3 cards that can all fuse with each to make 3 different fusions bugs out the fusion selection and prevents any from being fused. triple fusions don't properly display the money they give. Shadowman crashes if you have fusions from other mods. Power Pop's effect persists outside of the game it was made in.

V1.1.2

Added artist name text to Localization so that this mod no longer crashes upon loading Ortalab. This addition in the first place was meant to be a sort of cross-mod code, so it's ironic that it made the two incompatible.
All fusions are set to correct their sell values on creation now, using a really inefficient method. But it works!
Time Keeper now says "Patience" when he gains another Discard at the end of round, instead of every time you gain a discard at the start of a blind. This is how it was intended.
Energy Drink now spawns a Runner when it runs out of chips. This is for all those times where if you don't play a straight immediately after fusing this joker, you tend to lose it and feel like you just wasted a lot of money. It also passes down it's edition to the runner so if you had a negative Icecream and wanted to pass it to a permanent Runner, then there's an option for you. A bit roundabout so I don't see it being abusable.

Added Fusions: Water Bottle "Dry Jokes are Thirsty Work", Kintusgi, Greener Joker, Paranormal Joker, Black Soul, Bargaining Chips, Giant Beanstalk

Known bugs: Rewards Card probably negates other debt based jokers. Shadowman is entirely broken and has had his fusion disabled. Gold Skipper text should use accurate splash text, and use splashed cards to increase dollars gained, but doesn't yet. Bargaining Chips doesn't show confirmation message of the blind being counted. Power Pop's effect persists outside of the game it was made in.

v1.1.1

Prosopagnosia gives $2 instead of $1, so now it's better than Faceless Joker when discarding 3 face cards.
Over and Out gives x1.10 chips and x1.4 mult instead of just x1.5 mult, to keep with 10 4 theme. Also makes 10s and 4s always score as there were and still are a few cases where the fused version will give a worse score, but at least now it has a bit more utility.
Optimist gives 3 discards instead of 2
Serial Killer gives 50% of sell value instead of 25%, so that it can no longer gain an amount that would have been less than Madness would have gotten. Still worse than madness when going for an eternal build.
Melancholy Phantom gives X0.25 Mult instead of X0.10 per added card. Adds chips based on strength of Hologram when fused. Art redone.
Oscar Best Actor renamed to Masquerade, now retriggers held in hand face cards again. Art redone.
Bribery Joker renamed to Lucid Dreaming, now gives +1 more mult. Art redone.
Fight a Bull renamed and re-arted into Horse.
Redid all fusion costs.

Added fusions: Minotaur, Time Keeper, Four Inch Gap, Cave Painting, Skipper, Two Heads, Ivy, Dye Pack, Scratch, Black Hearted, Cut and Pasted Joker, Alloy Joker, Midas Hand, and Stew and Dumplings

Added gold fusions: Skipper, and Electrum Joker

Known bugs: Rewards Card probably negates other debt based jokers. Shadowman is entirely broken and has had his fusion disabled. Gold Skipper text should use accurate splash text, and use splashed cards to increase dollars gained, but doesn't yet. Power Pop's effect persists outside of the game it was made in.

v1.1.0

Mod taken over by Minus. Everything is working again. New art made for Energy Drink and Over and Out by Minus.
