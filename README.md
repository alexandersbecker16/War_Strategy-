# Iron Meridian

A browser strategy war game in one file (`index.html`). There's nothing to install. It runs on Windows 11 (Edge, Chrome or Firefox) and on phones and tablets (Safari or Chrome).

## How to run

- **Windows 11:** download `index.html` and double-click it. It opens in your default browser.
- **Phone or tablet:** open the hosted link, or put `index.html` on the device and open it in the browser. The map supports tap, drag and pinch-zoom.
- **Hosting it yourself (optional):** turn on GitHub Pages for this repo (Settings → Pages → deploy from branch). The game is then at `https://<user>.github.io/War_Strategy-/`.

## What the game does

- **Real world map.** The map is the actual world: coastlines from Natural Earth (public domain) in a Miller projection, from 78°N to 56°S. Every new game carves it into 20–48 random nations, each with a real city as its capital (Paris, Tokyo, Lagos, São Paulo and so on). 226 real cities appear on the map, and cities are worth several times a normal street. Small islands belong to the nearest nation. Map sizes go up to Ultra (640×290 squares, the default), drawn from Natural Earth's 10m coastlines, and the map renders at up to 3× pixel density on high-DPI screens. Every square on the map is one street block with its own street and district name. Hover over a square, or tap it, to see them. Territory changes hands one street at a time.
- **Bright spots.** The world's real centres of education, science and technology glow on the map like city lights at night: San Francisco, Boston, New York, London, Tokyo, Singapore, Seoul, Shenzhen, Zurich, Tel Aviv, Bengaluru and about 30 more, each placed where it really is. Every city has three levels, Education, Science and Tech (0–100), and its brightness is their average. Tap any city your alliance holds to invest in one of them. The money comes out of the owning nation's economy (about 1.5–4% per investment, dearer as a field develops), one investment per field per month. At brightness 40 a city becomes a bright spot. It attracts people (more income), adds research every month, and multiplies its nation's combat power: the brighter the city, the bigger the boost, up to ×1.6 for a nation with several hubs. The boost shows in the strength badges, Intel (Innovation) and combat. Captured cities lose 15% of their development and 40% of their attracted talent as people flee. Computer nations invest too. The World tab ranks the brightest cities.
- **Strength on the map.** Every nation shows a badge with its combat power (troops × science × morale) and a bar comparing it with the strongest nation in the world, edged in its alliance color. Toggle the badges with the shield button under the zoom controls, or press S.
- **Modern demographic blocs.** Each nation belongs to the bloc where its capital actually sits: Atlantic, East Asian, Eurasian Steppe, Gulf & Levant, South Asian, Latin, Sub-Saharan and Austro-Pacific. The bloc sets its growth rate, its foreign-policy temperament and its names.
- **Equal start.** Every nation starts with exactly the same population, income (counting its cities), science and combat power. Every alliance gets the same number of nations: the nation count is rounded to a multiple of the alliance count, e.g. 20 nations in 3 alliances becomes 21. So every alliance starts equal too, and alliances are grouped to hold about the same land. Nations still differ in land (geography), bloc growth rate, foreign policy and position on the map, so strategy decides the war. Wealth gaps appear as the war goes on.
- **You get one nation in one alliance** and command that whole alliance. Your home nation is purple everywhere it appears. On the map it has a light purple outline and a ring around its capital, and your allies are yellow. The computer runs every other alliance. It sets budgets, gangs up on weak targets, declares war when it has the edge and offers peace when it's losing.
- **Smarter computer alliances at war.** They turn stored science into troops while at war, flat out unless clearly winning, and immediately on any front that's about to break. In head-to-head tests this beat the old AI in about 3 games out of 4. They also go after capitals within reach, finish off nations close to surrender and hit back at whoever is attacking them. Before a likely war with a stronger neighbor they move their budget to a war footing. They pile onto a strong alliance that's already fighting elsewhere and gang up on any alliance that holds more than 40% of the world. They avoid opening a second front while losing, and make peace on their quietest front when fighting several wars at once.
- **Anyone can declare war on anyone, even their own allies.** You can declare war on any alliance or on a member of your own. Computer nations can now do it too: a strong nation next to a much weaker ally may turn on it to grab its land. This is more likely for Opportunists, in Anarchy, and once an alliance has no outside enemies left. Your home nation never does this on its own, but your other members can.
- **Your nation's economy:** pick Mixed, Free market, State-planned, War economy, Knowledge economy or Resource exporter at setup, and switch in the Command tab (once every 6 months). It stacks on top of the world economic policy.
- **Weapons program:** turns stored science into troops, automatically by default. At peace your science is saved, so every troop fights better. At war it's converted at full rate unless you're clearly winning, and any member about to be overrun converts 15% at once. Rich nations get up to 3× more troops per point of science, so for them a heavy Science budget is also the fastest route to a big army. Move the Convert slider in Command to run it by hand. Computer alliances use the same rules.
- **No single budget line wins.** Military buys troops, science multiplies the strength of every troop, and the economy funds both. Each line has diminishing returns: recruiting and training saturate, research gets dearer, and a maturing economy grows more slowly. So an all-military budget falls behind a mixed one within months. In test wars it ended 3 years with about 10% of the world, against 21–26% for mixed budgets, and it was the weakest after just 1 year. The Command tab shows your alliance's projected strength in 1 and 2 years for your budget, next to all-military, all-economy and all-science.
- **Budget balance by population and wealth.** Military money buys and maintains troops (troops cost upkeep), science makes every troop stronger, and the economy grows the income that funds both. Troops are cheaper where income per person is low, and research has a fixed price, so rich nations progress fastest. So the best mix depends on the nation: poor, populous nations should mass troops and rich nations should buy science. *Tailor each nation's budget* (on by default) does this automatically. The Military / Economy / Science sliders always add up to 100%, with one-tap presets, and moving them switches tailoring off. Any of your nations can also get its own budget in Intel. The top of the Intel tab ranks every nation by total wealth (a year of income plus its economy's value), with its share of world wealth.
- **Difficulty: Easy, Medium, Hard or Expert.** Pick it at the top of the setup screen. It shows in the top bar and in the Game menu. Every nation still starts equal. The difference is how the computer alliances play:
  - **Easy:** they earn 20% less, fight 15% weaker, miss openings (exposed capitals, nations close to surrender), rarely gang up on you and accept peace readily.
  - **Medium:** the standard game. They play by exactly the same rules as you.
  - **Hard:** they earn 10% more, fight 5% harder, target you more often and gang up on you once you hold 33% of the world.
  - **Expert:** they earn 30% more, fight 20% harder, single you out, gang up on you at 25% of the world and rarely accept peace.
- **World settings you choose:**
  - **Economy:** Free-trade, Mixed, Protectionism or War economy.
  - **Military doctrine:** Blitzkrieg, Conventional, Fortress or High-tech.
  - **Foreign policy:** Total war, Realpolitik, Cold war or Anarchy.
- **Betrayal.** Any nation can backstab its alliance. The remaining members then split according to each one's own foreign policy:
  - Loyalists stay.
  - Pragmatists join whichever side is stronger.
  - Opportunists tend to follow the traitor.
  - Isolationists may go neutral.

  You can betray your own alliance from the World tab.
- **Goal.** Your own home nation must conquer the world (or 75% / 60% of it, if you pick that setting). Your alliance getting there is not enough: once it dominates the map, the game tells you to turn on your allies and take their land too. The top bar shows your nation's share next to your alliance's. The game has a hard time limit of 20–90 minutes. When time runs out, you win only if your nation holds more land than any other alliance and any single ally.
- **Keep playing after the war.** When the game ends in victory (or the clock runs out), choose *Keep playing* to stay in the same world with no clock and no end. The World tab then lists every conquered nation whose capital you hold: *Free* gives it back its homeland at peace (with a 2-year truce), *Uprising* lets it rise up with a fresh army and fight you. Conquered nations also rise up on their own now and then (turn this off in the World tab). Budgets, city investment, diplomacy and orders all keep working. You can also pick *Keep playing* later from the Game menu.
- **Autosave.** The game saves to the browser after every game month and whenever you refresh or close the page. When you reopen it, it picks up where you left off. Saves stay on the device and browser where you played and don't sync between devices.

## Ways to make it faster

1. Small map, 20–28 nations, 2–3 alliances.
2. Blitzkrieg doctrine with Total war: fronts move 60% faster and there's no peaceful build-up.
3. Victory at 75% or 60% instead of 100%. The last stretch is mostly mopping up.
4. Surrender at "40% left", so beaten nations give up sooner.
5. Play at 4× or 8× and pause (space bar) only to give orders. Keys 1–4 set the speed.
6. Leave auto-command on and only direct the main attack. Turn on autopilot to fast-forward.
7. Turn off "pause on major events" so pop-ups don't interrupt play. Events still go to the Log.
8. Put 60–70% of the budget into Military once you're at war, and send several members against one weak neighbor at a time.
