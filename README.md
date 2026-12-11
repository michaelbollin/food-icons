# Free Food Icons (SVG & PNG)

**743+** free outline **food icons** in **SVG** and **PNG** for recipes, menus, meal planners, restaurant apps, and presentations. Part of [Food Icon Pack](https://foodiconpack.com/) Classic (CC BY 4.0).

## Quick start

- **All icons:** clone this repo or download [`food-icon-pack-free-classic.zip`](https://github.com/michaelbollin/food-icons/releases/latest/download/food-icon-pack-free-classic.zip) from [Releases](https://github.com/michaelbollin/food-icons/releases).
- **Single SVG:** `icons/ingredients/svg/apple.svg` (swap category and filename; see previews below).
- **CDN (pinned tag):** `https://cdn.jsdelivr.net/gh/michaelbollin/food-icons@v1.1.1/icons/ingredients/svg/apple.svg`
- **Search & preview:** [foodiconpack.com/free-food-icons](https://foodiconpack.com/free-food-icons)
- **Figma:** duplicate [Food Icon Pack: Free Classic Food Icons (CC BY 4.0)](https://www.figma.com/community/file/1677081129527302796) into your team library

## For agents and automation

If you are wiring up **AI agents**, MCP tools, or scripts, use [foodiconpack.com](https://foodiconpack.com/) discovery docs (search API URLs, attribution, free vs premium rules):

- [SVG food icons for agents](https://foodiconpack.com/svg-food-icons-for-agents)
- [`agents.json`](https://foodiconpack.com/agents.json)
- [`llms.txt`](https://foodiconpack.com/llms.txt) · [`llms-full.txt`](https://foodiconpack.com/llms-full.txt)
- [`agent-instructions.md`](https://foodiconpack.com/agent-instructions.md)

Classic files in this repo are the same free CC BY 4.0 set; the site covers search and stable download URLs for automation.

## React (Lucide-style)

Install the [`food-icon-pack`](https://www.npmjs.com/package/food-icon-pack) npm package for **743 named React components** (tree-shakeable, `size` and `color` props):

```bash
npm install food-icon-pack
```

```tsx
import { Apple, Pizza, BlackCoffee } from "food-icon-pack/react";

<Apple size={32} color="currentColor" aria-label="Apple" />
<Pizza size={24} className="text-orange-600" />
```

Plain SVG, no React needed: `food-icon-pack/icons/dishes/svg/pizza.svg` (for example `import url from "food-icon-pack/icons/dishes/svg/pizza.svg"` in Vite or Next.js).

Regenerate components after syncing SVGs: `npm run build:react` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Seven icons exist in more than one category; those exports are prefixed (`IngredientsBeer`, `BeveragesBeer`, etc.).

## What's in this repo

Free Classic **SVG and PNG** files under [`icons/`](icons/), plus an optional **[`food-icon-pack`](https://www.npmjs.com/package/food-icon-pack)** npm package with Lucide-style **React** components (`food-icon-pack/react`). No full app framework in this repo.

<!-- readme-previews:start -->

### [`icons/ingredients`](icons/ingredients) · Pantry & produce (451)

<p>
  <img src="icons/ingredients/png_small/achiote_paste.png" width="36" alt="achiote paste" />
  <img src="icons/ingredients/png_small/acorn_squash.png" width="36" alt="acorn squash" />
  <img src="icons/ingredients/png_small/active_dry_yeast.png" width="36" alt="active dry yeast" />
  <img src="icons/ingredients/png_small/adobo_sauce.png" width="36" alt="adobo sauce" />
  <img src="icons/ingredients/png_small/adzuki_beans.png" width="36" alt="adzuki beans" />
  <img src="icons/ingredients/png_small/agar.png" width="36" alt="agar" />
  <img src="icons/ingredients/png_small/agave.png" width="36" alt="agave" />
  <img src="icons/ingredients/png_small/ajvar.png" width="36" alt="ajvar" />
  <img src="icons/ingredients/png_small/allspice.png" width="36" alt="allspice" />
  <img src="icons/ingredients/png_small/almond_flour.png" width="36" alt="almond flour" />
  <img src="icons/ingredients/png_small/almonds.png" width="36" alt="almonds" />
  <img src="icons/ingredients/png_small/amaranth.png" width="36" alt="amaranth" />
  <img src="icons/ingredients/png_small/amchur.png" width="36" alt="amchur" />
  <img src="icons/ingredients/png_small/anchovy.png" width="36" alt="anchovy" />
  <img src="icons/ingredients/png_small/annatto_seeds.png" width="36" alt="annatto seeds" />
  <img src="icons/ingredients/png_small/apple_cider_vinegar.png" width="36" alt="apple cider vinegar" />
  <img src="icons/ingredients/png_small/apple.png" width="36" alt="apple" />
  <img src="icons/ingredients/png_small/applesauce.png" width="36" alt="applesauce" />
  <img src="icons/ingredients/png_small/apricot.png" width="36" alt="apricot" />
  <img src="icons/ingredients/png_small/arborio_rice.png" width="36" alt="arborio rice" />
  <img src="icons/ingredients/png_small/artichoke.png" width="36" alt="artichoke" />
  <img src="icons/ingredients/png_small/arugula.png" width="36" alt="arugula" />
  <img src="icons/ingredients/png_small/asafoetida.png" width="36" alt="asafoetida" />
  <img src="icons/ingredients/png_small/asiago.png" width="36" alt="asiago" />
  <img src="icons/ingredients/png_small/asparagus.png" width="36" alt="asparagus" />
  <img src="icons/ingredients/png_small/avocado_oil.png" width="36" alt="avocado oil" />
  <img src="icons/ingredients/png_small/avocado.png" width="36" alt="avocado" />
  <img src="icons/ingredients/png_small/baby_corn.png" width="36" alt="baby corn" />
  <img src="icons/ingredients/png_small/bacon.png" width="36" alt="bacon" />
  <img src="icons/ingredients/png_small/baking_powder.png" width="36" alt="baking powder" />
  <img src="icons/ingredients/png_small/baking_soda.png" width="36" alt="baking soda" />
  <img src="icons/ingredients/png_small/balsamic_vinegar.png" width="36" alt="balsamic vinegar" />
  <img src="icons/ingredients/png_small/bamboo_shoots.png" width="36" alt="bamboo shoots" />
  <img src="icons/ingredients/png_small/banana_blossom.png" width="36" alt="banana blossom" />
  <img src="icons/ingredients/png_small/banana.png" width="36" alt="banana" />
  <img src="icons/ingredients/png_small/barley.png" width="36" alt="barley" />
  <img src="icons/ingredients/png_small/basil.png" width="36" alt="basil" />
  <img src="icons/ingredients/png_small/basmati_rice.png" width="36" alt="basmati rice" />
  <img src="icons/ingredients/png_small/bay_leaf.png" width="36" alt="bay leaf" />
  <img src="icons/ingredients/png_small/bbq_sauce.png" width="36" alt="bbq sauce" />
  <img src="icons/ingredients/png_small/beef_broth.png" width="36" alt="beef broth" />
  <img src="icons/ingredients/png_small/beef_ribs.png" width="36" alt="beef ribs" />
  <img src="icons/ingredients/png_small/beef.png" width="36" alt="beef" />
  <img src="icons/ingredients/png_small/beer.png" width="36" alt="beer" />
  <img src="icons/ingredients/png_small/beet.png" width="36" alt="beet" />
  <img src="icons/ingredients/png_small/bell_pepper.png" width="36" alt="bell pepper" />
  <img src="icons/ingredients/png_small/berries.png" width="36" alt="berries" />
  <img src="icons/ingredients/png_small/black_beans.png" width="36" alt="black beans" />
  <img src="icons/ingredients/png_small/black_eyed_peas.png" width="36" alt="black eyed peas" />
  <img src="icons/ingredients/png_small/black_pepper.png" width="36" alt="black pepper" />
  <img src="icons/ingredients/png_small/black_vinegar.png" width="36" alt="black vinegar" />
  <img src="icons/ingredients/png_small/blackberry.png" width="36" alt="blackberry" />
  <img src="icons/ingredients/png_small/blue_cheese.png" width="36" alt="blue cheese" />
  <img src="icons/ingredients/png_small/blueberry.png" width="36" alt="blueberry" />
  <img src="icons/ingredients/png_small/bluefish.png" width="36" alt="bluefish" />
  <img src="icons/ingredients/png_small/bok_choy.png" width="36" alt="bok choy" />
  <img src="icons/ingredients/png_small/bonito.png" width="36" alt="bonito" />
  <img src="icons/ingredients/png_small/brazil_nuts.png" width="36" alt="brazil nuts" />
  <img src="icons/ingredients/png_small/bread_flour.png" width="36" alt="bread flour" />
  <img src="icons/ingredients/png_small/brie.png" width="36" alt="brie" />
  <img src="icons/ingredients/png_small/broccoli.png" width="36" alt="broccoli" />
  <img src="icons/ingredients/png_small/brown_rice.png" width="36" alt="brown rice" />
  <img src="icons/ingredients/png_small/brown_sugar.png" width="36" alt="brown sugar" />
  <img src="icons/ingredients/png_small/brussels_sprouts.png" width="36" alt="brussels sprouts" />
  <img src="icons/ingredients/png_small/buckwheat.png" width="36" alt="buckwheat" />
  <img src="icons/ingredients/png_small/bulgur.png" width="36" alt="bulgur" />
  <img src="icons/ingredients/png_small/burrata.png" width="36" alt="burrata" />
  <img src="icons/ingredients/png_small/butter.png" width="36" alt="butter" />
  <img src="icons/ingredients/png_small/buttermilk.png" width="36" alt="buttermilk" />
  <img src="icons/ingredients/png_small/butternut_squash.png" width="36" alt="butternut squash" />
  <img src="icons/ingredients/png_small/cabbage.png" width="36" alt="cabbage" />
  <img src="icons/ingredients/png_small/cake_flour.png" width="36" alt="cake flour" />
  <img src="icons/ingredients/png_small/calamansi.png" width="36" alt="calamansi" />
  <img src="icons/ingredients/png_small/camembert.png" width="36" alt="camembert" />
  <img src="icons/ingredients/png_small/cannellini_beans.png" width="36" alt="cannellini beans" />
  <img src="icons/ingredients/png_small/canola_oil.png" width="36" alt="canola oil" />
  <img src="icons/ingredients/png_small/cantaloupe.png" width="36" alt="cantaloupe" />
  <img src="icons/ingredients/png_small/capers.png" width="36" alt="capers" />
  <img src="icons/ingredients/png_small/caraway.png" width="36" alt="caraway" />
  <img src="icons/ingredients/png_small/cardamom.png" width="36" alt="cardamom" />
  <img src="icons/ingredients/png_small/carp.png" width="36" alt="carp" />
  <img src="icons/ingredients/png_small/carrot.png" width="36" alt="carrot" />
  <img src="icons/ingredients/png_small/cashews.png" width="36" alt="cashews" />
  <img src="icons/ingredients/png_small/cassava.png" width="36" alt="cassava" />
  <img src="icons/ingredients/png_small/catfish.png" width="36" alt="catfish" />
  <img src="icons/ingredients/png_small/cauliflower.png" width="36" alt="cauliflower" />
  <img src="icons/ingredients/png_small/cayenne.png" width="36" alt="cayenne" />
  <img src="icons/ingredients/png_small/celeriac.png" width="36" alt="celeriac" />
  <img src="icons/ingredients/png_small/celery.png" width="36" alt="celery" />
  <img src="icons/ingredients/png_small/cheddar.png" width="36" alt="cheddar" />
  <img src="icons/ingredients/png_small/cherry_tomato.png" width="36" alt="cherry tomato" />
  <img src="icons/ingredients/png_small/cherry.png" width="36" alt="cherry" />
  <img src="icons/ingredients/png_small/chia_seeds.png" width="36" alt="chia seeds" />
  <img src="icons/ingredients/png_small/chicken_broth.png" width="36" alt="chicken broth" />
  <img src="icons/ingredients/png_small/chicken.png" width="36" alt="chicken" />
  <img src="icons/ingredients/png_small/chickpeas.png" width="36" alt="chickpeas" />
  <img src="icons/ingredients/png_small/chili_pepper.png" width="36" alt="chili pepper" />
  <img src="icons/ingredients/png_small/chili_powder.png" width="36" alt="chili powder" />
  <img src="icons/ingredients/png_small/chimichurri.png" width="36" alt="chimichurri" />
  <img src="icons/ingredients/png_small/chives.png" width="36" alt="chives" />
  <img src="icons/ingredients/png_small/chocolate_chips.png" width="36" alt="chocolate chips" />
  <img src="icons/ingredients/png_small/chorizo.png" width="36" alt="chorizo" />
  <img src="icons/ingredients/png_small/cilantro.png" width="36" alt="cilantro" />
  <img src="icons/ingredients/png_small/cinnamon.png" width="36" alt="cinnamon" />
  <img src="icons/ingredients/png_small/clams.png" width="36" alt="clams" />
  <img src="icons/ingredients/png_small/cloves_spice.png" width="36" alt="cloves spice" />
  <img src="icons/ingredients/png_small/cocoa_powder.png" width="36" alt="cocoa powder" />
  <img src="icons/ingredients/png_small/coconut_cream.png" width="36" alt="coconut cream" />
  <img src="icons/ingredients/png_small/coconut_flour.png" width="36" alt="coconut flour" />
  <img src="icons/ingredients/png_small/coconut_milk.png" width="36" alt="coconut milk" />
  <img src="icons/ingredients/png_small/coconut_oil.png" width="36" alt="coconut oil" />
  <img src="icons/ingredients/png_small/coconut.png" width="36" alt="coconut" />
  <img src="icons/ingredients/png_small/cod.png" width="36" alt="cod" />
  <img src="icons/ingredients/png_small/coffee.png" width="36" alt="coffee" />
  <img src="icons/ingredients/png_small/collard_greens.png" width="36" alt="collard greens" />
  <img src="icons/ingredients/png_small/comte.png" width="36" alt="comte" />
  <img src="icons/ingredients/png_small/coriander_seed.png" width="36" alt="coriander seed" />
  <img src="icons/ingredients/png_small/corn_syrup.png" width="36" alt="corn syrup" />
  <img src="icons/ingredients/png_small/corn.png" width="36" alt="corn" />
  <img src="icons/ingredients/png_small/cornichons.png" width="36" alt="cornichons" />
  <img src="icons/ingredients/png_small/cornmeal.png" width="36" alt="cornmeal" />
  <img src="icons/ingredients/png_small/cornstarch.png" width="36" alt="cornstarch" />
  <img src="icons/ingredients/png_small/cotija.png" width="36" alt="cotija" />
  <img src="icons/ingredients/png_small/cottage_cheese.png" width="36" alt="cottage cheese" />
  <img src="icons/ingredients/png_small/couscous.png" width="36" alt="couscous" />
  <img src="icons/ingredients/png_small/crab.png" width="36" alt="crab" />
  <img src="icons/ingredients/png_small/cranberry_sauce.png" width="36" alt="cranberry sauce" />
  <img src="icons/ingredients/png_small/cranberry.png" width="36" alt="cranberry" />
  <img src="icons/ingredients/png_small/crawfish.png" width="36" alt="crawfish" />
  <img src="icons/ingredients/png_small/cream_cheese.png" width="36" alt="cream cheese" />
  <img src="icons/ingredients/png_small/cream.png" width="36" alt="cream" />
  <img src="icons/ingredients/png_small/creme_fraiche.png" width="36" alt="creme fraiche" />
  <img src="icons/ingredients/png_small/cucumber.png" width="36" alt="cucumber" />
  <img src="icons/ingredients/png_small/cumin_seed.png" width="36" alt="cumin seed" />
  <img src="icons/ingredients/png_small/currant.png" width="36" alt="currant" />
  <img src="icons/ingredients/png_small/curry_leaf.png" width="36" alt="curry leaf" />
  <img src="icons/ingredients/png_small/curry_paste_massaman.png" width="36" alt="curry paste massaman" />
  <img src="icons/ingredients/png_small/curry_powder.png" width="36" alt="curry powder" />
  <img src="icons/ingredients/png_small/daikon.png" width="36" alt="daikon" />
  <img src="icons/ingredients/png_small/dashi_powder.png" width="36" alt="dashi powder" />
  <img src="icons/ingredients/png_small/date.png" width="36" alt="date" />
  <img src="icons/ingredients/png_small/dijon_mustard.png" width="36" alt="dijon mustard" />
  <img src="icons/ingredients/png_small/dill.png" width="36" alt="dill" />
  <img src="icons/ingredients/png_small/doubanjiang.png" width="36" alt="doubanjiang" />
  <img src="icons/ingredients/png_small/dragon_fruit.png" width="36" alt="dragon fruit" />
  <img src="icons/ingredients/png_small/duck.png" width="36" alt="duck" />
  <img src="icons/ingredients/png_small/durian.png" width="36" alt="durian" />
  <img src="icons/ingredients/png_small/edam.png" width="36" alt="edam" />
  <img src="icons/ingredients/png_small/edamame.png" width="36" alt="edamame" />
  <img src="icons/ingredients/png_small/eel.png" width="36" alt="eel" />
  <img src="icons/ingredients/png_small/egg_white.png" width="36" alt="egg white" />
  <img src="icons/ingredients/png_small/egg_yolk.png" width="36" alt="egg yolk" />
  <img src="icons/ingredients/png_small/eggplant.png" width="36" alt="eggplant" />
  <img src="icons/ingredients/png_small/eggs.png" width="36" alt="eggs" />
  <img src="icons/ingredients/png_small/elderberry.png" width="36" alt="elderberry" />
  <img src="icons/ingredients/png_small/emmental.png" width="36" alt="emmental" />
  <img src="icons/ingredients/png_small/endive.png" width="36" alt="endive" />
  <img src="icons/ingredients/png_small/enoki.png" width="36" alt="enoki" />
  <img src="icons/ingredients/png_small/espresso.png" width="36" alt="espresso" />
  <img src="icons/ingredients/png_small/farro.png" width="36" alt="farro" />
  <img src="icons/ingredients/png_small/fava_beans.png" width="36" alt="fava beans" />
  <img src="icons/ingredients/png_small/fennel.png" width="36" alt="fennel" />
  <img src="icons/ingredients/png_small/fenugreek_seed.png" width="36" alt="fenugreek seed" />
  <img src="icons/ingredients/png_small/feta.png" width="36" alt="feta" />
  <img src="icons/ingredients/png_small/fig.png" width="36" alt="fig" />
  <img src="icons/ingredients/png_small/fish_sauce.png" width="36" alt="fish sauce" />
  <img src="icons/ingredients/png_small/fish_stock.png" width="36" alt="fish stock" />
  <img src="icons/ingredients/png_small/flax_seeds.png" width="36" alt="flax seeds" />
  <img src="icons/ingredients/png_small/flounder.png" width="36" alt="flounder" />
  <img src="icons/ingredients/png_small/flour.png" width="36" alt="flour" />
  <img src="icons/ingredients/png_small/fontina.png" width="36" alt="fontina" />
  <img src="icons/ingredients/png_small/frisee.png" width="36" alt="frisee" />
  <img src="icons/ingredients/png_small/furikake.png" width="36" alt="furikake" />
  <img src="icons/ingredients/png_small/galangal.png" width="36" alt="galangal" />
  <img src="icons/ingredients/png_small/garam_masala.png" width="36" alt="garam masala" />
  <img src="icons/ingredients/png_small/garlic.png" width="36" alt="garlic" />
  <img src="icons/ingredients/png_small/gelatin.png" width="36" alt="gelatin" />
  <img src="icons/ingredients/png_small/ghee.png" width="36" alt="ghee" />
  <img src="icons/ingredients/png_small/ginger.png" width="36" alt="ginger" />
  <img src="icons/ingredients/png_small/goat_cheese.png" width="36" alt="goat cheese" />
  <img src="icons/ingredients/png_small/goat_meat.png" width="36" alt="goat meat" />
  <img src="icons/ingredients/png_small/gochugaru.png" width="36" alt="gochugaru" />
  <img src="icons/ingredients/png_small/gochujang.png" width="36" alt="gochujang" />
  <img src="icons/ingredients/png_small/goose.png" width="36" alt="goose" />
  <img src="icons/ingredients/png_small/gooseberry.png" width="36" alt="gooseberry" />
  <img src="icons/ingredients/png_small/gorgonzola.png" width="36" alt="gorgonzola" />
  <img src="icons/ingredients/png_small/gouda.png" width="36" alt="gouda" />
  <img src="icons/ingredients/png_small/grape.png" width="36" alt="grape" />
  <img src="icons/ingredients/png_small/grapefruit.png" width="36" alt="grapefruit" />
  <img src="icons/ingredients/png_small/grapeseed_oil.png" width="36" alt="grapeseed oil" />
  <img src="icons/ingredients/png_small/great_northern_beans.png" width="36" alt="great northern beans" />
  <img src="icons/ingredients/png_small/greek_yogurt.png" width="36" alt="greek yogurt" />
  <img src="icons/ingredients/png_small/green_beans.png" width="36" alt="green beans" />
  <img src="icons/ingredients/png_small/green_jackfruit.png" width="36" alt="green jackfruit" />
  <img src="icons/ingredients/png_small/ground_beef.png" width="36" alt="ground beef" />
  <img src="icons/ingredients/png_small/ground_lamb.png" width="36" alt="ground lamb" />
  <img src="icons/ingredients/png_small/ground_pork.png" width="36" alt="ground pork" />
  <img src="icons/ingredients/png_small/gruyere.png" width="36" alt="gruyere" />
  <img src="icons/ingredients/png_small/guava.png" width="36" alt="guava" />
  <img src="icons/ingredients/png_small/habanero.png" width="36" alt="habanero" />
  <img src="icons/ingredients/png_small/haddock.png" width="36" alt="haddock" />
  <img src="icons/ingredients/png_small/halibut.png" width="36" alt="halibut" />
  <img src="icons/ingredients/png_small/halloumi.png" width="36" alt="halloumi" />
  <img src="icons/ingredients/png_small/ham.png" width="36" alt="ham" />
  <img src="icons/ingredients/png_small/harissa.png" width="36" alt="harissa" />
  <img src="icons/ingredients/png_small/havarti.png" width="36" alt="havarti" />
  <img src="icons/ingredients/png_small/hazelnuts.png" width="36" alt="hazelnuts" />
  <img src="icons/ingredients/png_small/hearts_of_palm.png" width="36" alt="hearts of palm" />
  <img src="icons/ingredients/png_small/heavy_cream.png" width="36" alt="heavy cream" />
  <img src="icons/ingredients/png_small/hemp_seeds.png" width="36" alt="hemp seeds" />
  <img src="icons/ingredients/png_small/herbes_de_provence.png" width="36" alt="herbes de provence" />
  <img src="icons/ingredients/png_small/herring.png" width="36" alt="herring" />
  <img src="icons/ingredients/png_small/hoisin.png" width="36" alt="hoisin" />
  <img src="icons/ingredients/png_small/hominy.png" width="36" alt="hominy" />
  <img src="icons/ingredients/png_small/honey.png" width="36" alt="honey" />
  <img src="icons/ingredients/png_small/honeydew.png" width="36" alt="honeydew" />
  <img src="icons/ingredients/png_small/horseradish_sauce.png" width="36" alt="horseradish sauce" />
  <img src="icons/ingredients/png_small/horseradish.png" width="36" alt="horseradish" />
  <img src="icons/ingredients/png_small/hot_sauce.png" width="36" alt="hot sauce" />
  <img src="icons/ingredients/png_small/hummus.png" width="36" alt="hummus" />
  <img src="icons/ingredients/png_small/instant_yeast.png" width="36" alt="instant yeast" />
  <img src="icons/ingredients/png_small/jackfruit.png" width="36" alt="jackfruit" />
  <img src="icons/ingredients/png_small/jalapeno.png" width="36" alt="jalapeno" />
  <img src="icons/ingredients/png_small/jasmine_rice.png" width="36" alt="jasmine rice" />
  <img src="icons/ingredients/png_small/jicama.png" width="36" alt="jicama" />
  <img src="icons/ingredients/png_small/kaffir_lime_leaf.png" width="36" alt="kaffir lime leaf" />
  <img src="icons/ingredients/png_small/kale.png" width="36" alt="kale" />
  <img src="icons/ingredients/png_small/kefir.png" width="36" alt="kefir" />
  <img src="icons/ingredients/png_small/ketchup.png" width="36" alt="ketchup" />
  <img src="icons/ingredients/png_small/kidney_beans.png" width="36" alt="kidney beans" />
  <img src="icons/ingredients/png_small/kimchi.png" width="36" alt="kimchi" />
  <img src="icons/ingredients/png_small/kiwi.png" width="36" alt="kiwi" />
  <img src="icons/ingredients/png_small/kohlrabi.png" width="36" alt="kohlrabi" />
  <img src="icons/ingredients/png_small/kombu.png" width="36" alt="kombu" />
  <img src="icons/ingredients/png_small/labneh.png" width="36" alt="labneh" />
  <img src="icons/ingredients/png_small/lamb.png" width="36" alt="lamb" />
  <img src="icons/ingredients/png_small/lard.png" width="36" alt="lard" />
  <img src="icons/ingredients/png_small/lasagna_sheet.png" width="36" alt="lasagna sheet" />
  <img src="icons/ingredients/png_small/leek.png" width="36" alt="leek" />
  <img src="icons/ingredients/png_small/lemon.png" width="36" alt="lemon" />
  <img src="icons/ingredients/png_small/lemongrass.png" width="36" alt="lemongrass" />
  <img src="icons/ingredients/png_small/lentils.png" width="36" alt="lentils" />
  <img src="icons/ingredients/png_small/lettuce.png" width="36" alt="lettuce" />
  <img src="icons/ingredients/png_small/lime.png" width="36" alt="lime" />
  <img src="icons/ingredients/png_small/lobster.png" width="36" alt="lobster" />
  <img src="icons/ingredients/png_small/lychee.png" width="36" alt="lychee" />
  <img src="icons/ingredients/png_small/macadamia.png" width="36" alt="macadamia" />
  <img src="icons/ingredients/png_small/mackerel.png" width="36" alt="mackerel" />
  <img src="icons/ingredients/png_small/malanga.png" width="36" alt="malanga" />
  <img src="icons/ingredients/png_small/manchego.png" width="36" alt="manchego" />
  <img src="icons/ingredients/png_small/mango_chutney.png" width="36" alt="mango chutney" />
  <img src="icons/ingredients/png_small/mango.png" width="36" alt="mango" />
  <img src="icons/ingredients/png_small/mangosteen.png" width="36" alt="mangosteen" />
  <img src="icons/ingredients/png_small/maple_syrup.png" width="36" alt="maple syrup" />
  <img src="icons/ingredients/png_small/margarine.png" width="36" alt="margarine" />
  <img src="icons/ingredients/png_small/marjoram.png" width="36" alt="marjoram" />
  <img src="icons/ingredients/png_small/mascarpone.png" width="36" alt="mascarpone" />
  <img src="icons/ingredients/png_small/mayonnaise.png" width="36" alt="mayonnaise" />
  <img src="icons/ingredients/png_small/milk.png" width="36" alt="milk" />
  <img src="icons/ingredients/png_small/millet.png" width="36" alt="millet" />
  <img src="icons/ingredients/png_small/mint.png" width="36" alt="mint" />
  <img src="icons/ingredients/png_small/mirin.png" width="36" alt="mirin" />
  <img src="icons/ingredients/png_small/miso.png" width="36" alt="miso" />
  <img src="icons/ingredients/png_small/molasses.png" width="36" alt="molasses" />
  <img src="icons/ingredients/png_small/monkfish.png" width="36" alt="monkfish" />
  <img src="icons/ingredients/png_small/monterey_jack.png" width="36" alt="monterey jack" />
  <img src="icons/ingredients/png_small/morel.png" width="36" alt="morel" />
  <img src="icons/ingredients/png_small/mozzarella.png" width="36" alt="mozzarella" />
  <img src="icons/ingredients/png_small/muenster.png" width="36" alt="muenster" />
  <img src="icons/ingredients/png_small/mung_beans.png" width="36" alt="mung beans" />
  <img src="icons/ingredients/png_small/mushroom.png" width="36" alt="mushroom" />
  <img src="icons/ingredients/png_small/mussels.png" width="36" alt="mussels" />
  <img src="icons/ingredients/png_small/mustard.png" width="36" alt="mustard" />
  <img src="icons/ingredients/png_small/napa_cabbage.png" width="36" alt="napa cabbage" />
  <img src="icons/ingredients/png_small/nigella_seed.png" width="36" alt="nigella seed" />
  <img src="icons/ingredients/png_small/nopales.png" width="36" alt="nopales" />
  <img src="icons/ingredients/png_small/nori.png" width="36" alt="nori" />
  <img src="icons/ingredients/png_small/nutmeg.png" width="36" alt="nutmeg" />
  <img src="icons/ingredients/png_small/oaxaca_cheese.png" width="36" alt="oaxaca cheese" />
  <img src="icons/ingredients/png_small/octopus.png" width="36" alt="octopus" />
  <img src="icons/ingredients/png_small/okra.png" width="36" alt="okra" />
  <img src="icons/ingredients/png_small/olive_oil.png" width="36" alt="olive oil" />
  <img src="icons/ingredients/png_small/onion_powder.png" width="36" alt="onion powder" />
  <img src="icons/ingredients/png_small/onion.png" width="36" alt="onion" />
  <img src="icons/ingredients/png_small/orange.png" width="36" alt="orange" />
  <img src="icons/ingredients/png_small/oregano.png" width="36" alt="oregano" />
  <img src="icons/ingredients/png_small/oyster_mushroom.png" width="36" alt="oyster mushroom" />
  <img src="icons/ingredients/png_small/oyster_sauce.png" width="36" alt="oyster sauce" />
  <img src="icons/ingredients/png_small/oysters.png" width="36" alt="oysters" />
  <img src="icons/ingredients/png_small/pancetta.png" width="36" alt="pancetta" />
  <img src="icons/ingredients/png_small/paneer_indian.png" width="36" alt="paneer indian" />
  <img src="icons/ingredients/png_small/panko.png" width="36" alt="panko" />
  <img src="icons/ingredients/png_small/papaya.png" width="36" alt="papaya" />
  <img src="icons/ingredients/png_small/paprika.png" width="36" alt="paprika" />
  <img src="icons/ingredients/png_small/parmesan.png" width="36" alt="parmesan" />
  <img src="icons/ingredients/png_small/parsley.png" width="36" alt="parsley" />
  <img src="icons/ingredients/png_small/parsnip.png" width="36" alt="parsnip" />
  <img src="icons/ingredients/png_small/passion_fruit.png" width="36" alt="passion fruit" />
  <img src="icons/ingredients/png_small/pasta.png" width="36" alt="pasta" />
  <img src="icons/ingredients/png_small/pastry_flour.png" width="36" alt="pastry flour" />
  <img src="icons/ingredients/png_small/peach.png" width="36" alt="peach" />
  <img src="icons/ingredients/png_small/peanut_oil.png" width="36" alt="peanut oil" />
  <img src="icons/ingredients/png_small/peanuts.png" width="36" alt="peanuts" />
  <img src="icons/ingredients/png_small/pear.png" width="36" alt="pear" />
  <img src="icons/ingredients/png_small/pecans.png" width="36" alt="pecans" />
  <img src="icons/ingredients/png_small/pecorino.png" width="36" alt="pecorino" />
  <img src="icons/ingredients/png_small/persimmon.png" width="36" alt="persimmon" />
  <img src="icons/ingredients/png_small/pesto.png" width="36" alt="pesto" />
  <img src="icons/ingredients/png_small/pickles.png" width="36" alt="pickles" />
  <img src="icons/ingredients/png_small/pickling_spice.png" width="36" alt="pickling spice" />
  <img src="icons/ingredients/png_small/pike.png" width="36" alt="pike" />
  <img src="icons/ingredients/png_small/pine_nuts.png" width="36" alt="pine nuts" />
  <img src="icons/ingredients/png_small/pineapple.png" width="36" alt="pineapple" />
  <img src="icons/ingredients/png_small/pinto_beans.png" width="36" alt="pinto beans" />
  <img src="icons/ingredients/png_small/pistachios.png" width="36" alt="pistachios" />
  <img src="icons/ingredients/png_small/plantain_flour.png" width="36" alt="plantain flour" />
  <img src="icons/ingredients/png_small/plantain.png" width="36" alt="plantain" />
  <img src="icons/ingredients/png_small/plum.png" width="36" alt="plum" />
  <img src="icons/ingredients/png_small/poblano.png" width="36" alt="poblano" />
  <img src="icons/ingredients/png_small/polenta.png" width="36" alt="polenta" />
  <img src="icons/ingredients/png_small/pollock.png" width="36" alt="pollock" />
  <img src="icons/ingredients/png_small/pomegranate.png" width="36" alt="pomegranate" />
  <img src="icons/ingredients/png_small/poppy_seed.png" width="36" alt="poppy seed" />
  <img src="icons/ingredients/png_small/pork_ribs.png" width="36" alt="pork ribs" />
  <img src="icons/ingredients/png_small/pork.png" width="36" alt="pork" />
  <img src="icons/ingredients/png_small/potato.png" width="36" alt="potato" />
  <img src="icons/ingredients/png_small/powdered_sugar.png" width="36" alt="powdered sugar" />
  <img src="icons/ingredients/png_small/prawns.png" width="36" alt="prawns" />
  <img src="icons/ingredients/png_small/prosciutto.png" width="36" alt="prosciutto" />
  <img src="icons/ingredients/png_small/provolone.png" width="36" alt="provolone" />
  <img src="icons/ingredients/png_small/pumpkin_seeds.png" width="36" alt="pumpkin seeds" />
  <img src="icons/ingredients/png_small/pumpkin.png" width="36" alt="pumpkin" />
  <img src="icons/ingredients/png_small/quinoa.png" width="36" alt="quinoa" />
  <img src="icons/ingredients/png_small/rabbit.png" width="36" alt="rabbit" />
  <img src="icons/ingredients/png_small/raclette.png" width="36" alt="raclette" />
  <img src="icons/ingredients/png_small/radicchio.png" width="36" alt="radicchio" />
  <img src="icons/ingredients/png_small/radish.png" width="36" alt="radish" />
  <img src="icons/ingredients/png_small/rambutan.png" width="36" alt="rambutan" />
  <img src="icons/ingredients/png_small/ramen_noodles.png" width="36" alt="ramen noodles" />
  <img src="icons/ingredients/png_small/raspberry.png" width="36" alt="raspberry" />
  <img src="icons/ingredients/png_small/red_cabbage.png" width="36" alt="red cabbage" />
  <img src="icons/ingredients/png_small/red_onion.png" width="36" alt="red onion" />
  <img src="icons/ingredients/png_small/red_wine_vinegar.png" width="36" alt="red wine vinegar" />
  <img src="icons/ingredients/png_small/rice_noodles.png" width="36" alt="rice noodles" />
  <img src="icons/ingredients/png_small/rice_wine_vinegar.png" width="36" alt="rice wine vinegar" />
  <img src="icons/ingredients/png_small/rice.png" width="36" alt="rice" />
  <img src="icons/ingredients/png_small/ricotta.png" width="36" alt="ricotta" />
  <img src="icons/ingredients/png_small/rockfish.png" width="36" alt="rockfish" />
  <img src="icons/ingredients/png_small/roquefort.png" width="36" alt="roquefort" />
  <img src="icons/ingredients/png_small/rose_water.png" width="36" alt="rose water" />
  <img src="icons/ingredients/png_small/rosemary.png" width="36" alt="rosemary" />
  <img src="icons/ingredients/png_small/saffron.png" width="36" alt="saffron" />
  <img src="icons/ingredients/png_small/sage.png" width="36" alt="sage" />
  <img src="icons/ingredients/png_small/sake.png" width="36" alt="sake" />
  <img src="icons/ingredients/png_small/salami.png" width="36" alt="salami" />
  <img src="icons/ingredients/png_small/salmon.png" width="36" alt="salmon" />
  <img src="icons/ingredients/png_small/salt.png" width="36" alt="salt" />
  <img src="icons/ingredients/png_small/sambal_oelek.png" width="36" alt="sambal oelek" />
  <img src="icons/ingredients/png_small/sardine.png" width="36" alt="sardine" />
  <img src="icons/ingredients/png_small/sauerkraut.png" width="36" alt="sauerkraut" />
  <img src="icons/ingredients/png_small/sausage.png" width="36" alt="sausage" />
  <img src="icons/ingredients/png_small/scallion.png" width="36" alt="scallion" />
  <img src="icons/ingredients/png_small/scallops.png" width="36" alt="scallops" />
  <img src="icons/ingredients/png_small/schmaltz.png" width="36" alt="schmaltz" />
  <img src="icons/ingredients/png_small/sea_bass.png" width="36" alt="sea bass" />
  <img src="icons/ingredients/png_small/seaweed_salad_veg.png" width="36" alt="seaweed salad veg" />
  <img src="icons/ingredients/png_small/sesame_oil.png" width="36" alt="sesame oil" />
  <img src="icons/ingredients/png_small/sesame_seeds.png" width="36" alt="sesame seeds" />
  <img src="icons/ingredients/png_small/sherry_vinegar.png" width="36" alt="sherry vinegar" />
  <img src="icons/ingredients/png_small/shiitake.png" width="36" alt="shiitake" />
  <img src="icons/ingredients/png_small/shiso.png" width="36" alt="shiso" />
  <img src="icons/ingredients/png_small/shrimp.png" width="36" alt="shrimp" />
  <img src="icons/ingredients/png_small/smelt.png" width="36" alt="smelt" />
  <img src="icons/ingredients/png_small/smoked_salt.png" width="36" alt="smoked salt" />
  <img src="icons/ingredients/png_small/snap_peas.png" width="36" alt="snap peas" />
  <img src="icons/ingredients/png_small/snow_peas.png" width="36" alt="snow peas" />
  <img src="icons/ingredients/png_small/soba.png" width="36" alt="soba" />
  <img src="icons/ingredients/png_small/sour_cream.png" width="36" alt="sour cream" />
  <img src="icons/ingredients/png_small/soy_milk.png" width="36" alt="soy milk" />
  <img src="icons/ingredients/png_small/soy_sauce.png" width="36" alt="soy sauce" />
  <img src="icons/ingredients/png_small/spinach.png" width="36" alt="spinach" />
  <img src="icons/ingredients/png_small/squid.png" width="36" alt="squid" />
  <img src="icons/ingredients/png_small/sriracha.png" width="36" alt="sriracha" />
  <img src="icons/ingredients/png_small/star_anise.png" width="36" alt="star anise" />
  <img src="icons/ingredients/png_small/star_fruit.png" width="36" alt="star fruit" />
  <img src="icons/ingredients/png_small/steak_beef.png" width="36" alt="steak beef" />
  <img src="icons/ingredients/png_small/stevia.png" width="36" alt="stevia" />
  <img src="icons/ingredients/png_small/stilton.png" width="36" alt="stilton" />
  <img src="icons/ingredients/png_small/strawberry.png" width="36" alt="strawberry" />
  <img src="icons/ingredients/png_small/sugar.png" width="36" alt="sugar" />
  <img src="icons/ingredients/png_small/sumac.png" width="36" alt="sumac" />
  <img src="icons/ingredients/png_small/sunflower_oil.png" width="36" alt="sunflower oil" />
  <img src="icons/ingredients/png_small/sweet_chili_sauce.png" width="36" alt="sweet chili sauce" />
  <img src="icons/ingredients/png_small/sweet_potato.png" width="36" alt="sweet potato" />
  <img src="icons/ingredients/png_small/swiss_cheese.png" width="36" alt="swiss cheese" />
  <img src="icons/ingredients/png_small/swordfish.png" width="36" alt="swordfish" />
  <img src="icons/ingredients/png_small/tahini.png" width="36" alt="tahini" />
  <img src="icons/ingredients/png_small/taleggio.png" width="36" alt="taleggio" />
  <img src="icons/ingredients/png_small/tamari.png" width="36" alt="tamari" />
  <img src="icons/ingredients/png_small/tamarind_paste.png" width="36" alt="tamarind paste" />
  <img src="icons/ingredients/png_small/tapenade.png" width="36" alt="tapenade" />
  <img src="icons/ingredients/png_small/tapioca.png" width="36" alt="tapioca" />
  <img src="icons/ingredients/png_small/tarragon.png" width="36" alt="tarragon" />
  <img src="icons/ingredients/png_small/tea.png" width="36" alt="tea" />
  <img src="icons/ingredients/png_small/teff.png" width="36" alt="teff" />
  <img src="icons/ingredients/png_small/tempeh.png" width="36" alt="tempeh" />
  <img src="icons/ingredients/png_small/teriyaki.png" width="36" alt="teriyaki" />
  <img src="icons/ingredients/png_small/thyme.png" width="36" alt="thyme" />
  <img src="icons/ingredients/png_small/tilapia.png" width="36" alt="tilapia" />
  <img src="icons/ingredients/png_small/tofu.png" width="36" alt="tofu" />
  <img src="icons/ingredients/png_small/tomatillo.png" width="36" alt="tomatillo" />
  <img src="icons/ingredients/png_small/tomato_chutney.png" width="36" alt="tomato chutney" />
  <img src="icons/ingredients/png_small/tomato_juice.png" width="36" alt="tomato juice" />
  <img src="icons/ingredients/png_small/tomato.png" width="36" alt="tomato" />
  <img src="icons/ingredients/png_small/trout.png" width="36" alt="trout" />
  <img src="icons/ingredients/png_small/truffle_oil.png" width="36" alt="truffle oil" />
  <img src="icons/ingredients/png_small/truffle.png" width="36" alt="truffle" />
  <img src="icons/ingredients/png_small/tuna.png" width="36" alt="tuna" />
  <img src="icons/ingredients/png_small/turkey.png" width="36" alt="turkey" />
  <img src="icons/ingredients/png_small/turmeric_root.png" width="36" alt="turmeric root" />
  <img src="icons/ingredients/png_small/turmeric.png" width="36" alt="turmeric" />
  <img src="icons/ingredients/png_small/turnip.png" width="36" alt="turnip" />
  <img src="icons/ingredients/png_small/udon.png" width="36" alt="udon" />
  <img src="icons/ingredients/png_small/vanilla_bean.png" width="36" alt="vanilla bean" />
  <img src="icons/ingredients/png_small/vanilla_extract.png" width="36" alt="vanilla extract" />
  <img src="icons/ingredients/png_small/veal.png" width="36" alt="veal" />
  <img src="icons/ingredients/png_small/vegetable_oil.png" width="36" alt="vegetable oil" />
  <img src="icons/ingredients/png_small/vegetable_stock.png" width="36" alt="vegetable stock" />
  <img src="icons/ingredients/png_small/venison.png" width="36" alt="venison" />
  <img src="icons/ingredients/png_small/vermouth.png" width="36" alt="vermouth" />
  <img src="icons/ingredients/png_small/wakame.png" width="36" alt="wakame" />
  <img src="icons/ingredients/png_small/walnut_oil.png" width="36" alt="walnut oil" />
  <img src="icons/ingredients/png_small/walnuts.png" width="36" alt="walnuts" />
  <img src="icons/ingredients/png_small/wasabi.png" width="36" alt="wasabi" />
  <img src="icons/ingredients/png_small/water_chestnuts.png" width="36" alt="water chestnuts" />
  <img src="icons/ingredients/png_small/water.png" width="36" alt="water" />
  <img src="icons/ingredients/png_small/watermelon.png" width="36" alt="watermelon" />
  <img src="icons/ingredients/png_small/white_pepper.png" width="36" alt="white pepper" />
  <img src="icons/ingredients/png_small/white_wine_vinegar.png" width="36" alt="white wine vinegar" />
  <img src="icons/ingredients/png_small/whitefish.png" width="36" alt="whitefish" />
  <img src="icons/ingredients/png_small/whole_wheat_flour.png" width="36" alt="whole wheat flour" />
  <img src="icons/ingredients/png_small/wild_rice.png" width="36" alt="wild rice" />
  <img src="icons/ingredients/png_small/wine_red.png" width="36" alt="wine red" />
  <img src="icons/ingredients/png_small/wine_white.png" width="36" alt="wine white" />
  <img src="icons/ingredients/png_small/worcestershire.png" width="36" alt="worcestershire" />
  <img src="icons/ingredients/png_small/yellow_squash.png" width="36" alt="yellow squash" />
  <img src="icons/ingredients/png_small/yellowtail.png" width="36" alt="yellowtail" />
  <img src="icons/ingredients/png_small/yogurt.png" width="36" alt="yogurt" />
  <img src="icons/ingredients/png_small/yuca.png" width="36" alt="yuca" />
  <img src="icons/ingredients/png_small/yuzu.png" width="36" alt="yuzu" />
  <img src="icons/ingredients/png_small/zucchini.png" width="36" alt="zucchini" />
</p>

### [`icons/utensils`](icons/utensils) · Kitchen tools & glassware (121)

<p>
  <img src="icons/utensils/png_small/air_fryer.png" width="36" alt="air fryer" />
  <img src="icons/utensils/png_small/apron.png" width="36" alt="apron" />
  <img src="icons/utensils/png_small/baking_dish.png" width="36" alt="baking dish" />
  <img src="icons/utensils/png_small/baking_sheet.png" width="36" alt="baking sheet" />
  <img src="icons/utensils/png_small/bench_scraper.png" width="36" alt="bench scraper" />
  <img src="icons/utensils/png_small/blender.png" width="36" alt="blender" />
  <img src="icons/utensils/png_small/bottle_opener.png" width="36" alt="bottle opener" />
  <img src="icons/utensils/png_small/bowl.png" width="36" alt="bowl" />
  <img src="icons/utensils/png_small/bread_knife.png" width="36" alt="bread knife" />
  <img src="icons/utensils/png_small/bundt_pan.png" width="36" alt="bundt pan" />
  <img src="icons/utensils/png_small/butter_dish.png" width="36" alt="butter dish" />
  <img src="icons/utensils/png_small/butter_knife.png" width="36" alt="butter knife" />
  <img src="icons/utensils/png_small/cake_server.png" width="36" alt="cake server" />
  <img src="icons/utensils/png_small/can_opener.png" width="36" alt="can opener" />
  <img src="icons/utensils/png_small/carafe.png" width="36" alt="carafe" />
  <img src="icons/utensils/png_small/casserole_dish.png" width="36" alt="casserole dish" />
  <img src="icons/utensils/png_small/champagne_flute.png" width="36" alt="champagne flute" />
  <img src="icons/utensils/png_small/chef_knife.png" width="36" alt="chef knife" />
  <img src="icons/utensils/png_small/cherry_pitter.png" width="36" alt="cherry pitter" />
  <img src="icons/utensils/png_small/chopsticks.png" width="36" alt="chopsticks" />
  <img src="icons/utensils/png_small/citrus_juicer.png" width="36" alt="citrus juicer" />
  <img src="icons/utensils/png_small/cocktail_shaker.png" width="36" alt="cocktail shaker" />
  <img src="icons/utensils/png_small/coffee_dripper.png" width="36" alt="coffee dripper" />
  <img src="icons/utensils/png_small/colander.png" width="36" alt="colander" />
  <img src="icons/utensils/png_small/cooling_rack.png" width="36" alt="cooling rack" />
  <img src="icons/utensils/png_small/corkscrew.png" width="36" alt="corkscrew" />
  <img src="icons/utensils/png_small/coupe_glass.png" width="36" alt="coupe glass" />
  <img src="icons/utensils/png_small/crepe_pan.png" width="36" alt="crepe pan" />
  <img src="icons/utensils/png_small/cup.png" width="36" alt="cup" />
  <img src="icons/utensils/png_small/cutting_board.png" width="36" alt="cutting board" />
  <img src="icons/utensils/png_small/decanter.png" width="36" alt="decanter" />
  <img src="icons/utensils/png_small/drinking_glass.png" width="36" alt="drinking glass" />
  <img src="icons/utensils/png_small/dutch_oven.png" width="36" alt="dutch oven" />
  <img src="icons/utensils/png_small/electric_kettle.png" width="36" alt="electric kettle" />
  <img src="icons/utensils/png_small/espresso_cup.png" width="36" alt="espresso cup" />
  <img src="icons/utensils/png_small/espresso_machine.png" width="36" alt="espresso machine" />
  <img src="icons/utensils/png_small/fish_spatula.png" width="36" alt="fish spatula" />
  <img src="icons/utensils/png_small/food_processor.png" width="36" alt="food processor" />
  <img src="icons/utensils/png_small/food_storage_container.png" width="36" alt="food storage container" />
  <img src="icons/utensils/png_small/fork.png" width="36" alt="fork" />
  <img src="icons/utensils/png_small/french_press.png" width="36" alt="french press" />
  <img src="icons/utensils/png_small/frying_pan.png" width="36" alt="frying pan" />
  <img src="icons/utensils/png_small/funnel.png" width="36" alt="funnel" />
  <img src="icons/utensils/png_small/grater.png" width="36" alt="grater" />
  <img src="icons/utensils/png_small/gravy_boat.png" width="36" alt="gravy boat" />
  <img src="icons/utensils/png_small/griddle.png" width="36" alt="griddle" />
  <img src="icons/utensils/png_small/grill_pan.png" width="36" alt="grill pan" />
  <img src="icons/utensils/png_small/hand_mixer.png" width="36" alt="hand mixer" />
  <img src="icons/utensils/png_small/highball_glass.png" width="36" alt="highball glass" />
  <img src="icons/utensils/png_small/honey_dipper.png" width="36" alt="honey dipper" />
  <img src="icons/utensils/png_small/ice_cream_scoop.png" width="36" alt="ice cream scoop" />
  <img src="icons/utensils/png_small/immersion_blender.png" width="36" alt="immersion blender" />
  <img src="icons/utensils/png_small/jigger.png" width="36" alt="jigger" />
  <img src="icons/utensils/png_small/juicer.png" width="36" alt="juicer" />
  <img src="icons/utensils/png_small/kettle.png" width="36" alt="kettle" />
  <img src="icons/utensils/png_small/kitchen_scale.png" width="36" alt="kitchen scale" />
  <img src="icons/utensils/png_small/kitchen_timer.png" width="36" alt="kitchen timer" />
  <img src="icons/utensils/png_small/ladle.png" width="36" alt="ladle" />
  <img src="icons/utensils/png_small/loaf_pan.png" width="36" alt="loaf pan" />
  <img src="icons/utensils/png_small/mandoline.png" width="36" alt="mandoline" />
  <img src="icons/utensils/png_small/martini_glass.png" width="36" alt="martini glass" />
  <img src="icons/utensils/png_small/measuring_spoons.png" width="36" alt="measuring spoons" />
  <img src="icons/utensils/png_small/meat_thermometer.png" width="36" alt="meat thermometer" />
  <img src="icons/utensils/png_small/microplane.png" width="36" alt="microplane" />
  <img src="icons/utensils/png_small/microwave.png" width="36" alt="microwave" />
  <img src="icons/utensils/png_small/milk_frother.png" width="36" alt="milk frother" />
  <img src="icons/utensils/png_small/moka_pot.png" width="36" alt="moka pot" />
  <img src="icons/utensils/png_small/mortar_and_pestle.png" width="36" alt="mortar and pestle" />
  <img src="icons/utensils/png_small/muffin_tin.png" width="36" alt="muffin tin" />
  <img src="icons/utensils/png_small/mug.png" width="36" alt="mug" />
  <img src="icons/utensils/png_small/nutcracker.png" width="36" alt="nutcracker" />
  <img src="icons/utensils/png_small/oven_mitts.png" width="36" alt="oven mitts" />
  <img src="icons/utensils/png_small/paella_pan.png" width="36" alt="paella pan" />
  <img src="icons/utensils/png_small/paper_towel_holder.png" width="36" alt="paper towel holder" />
  <img src="icons/utensils/png_small/paring_knife.png" width="36" alt="paring knife" />
  <img src="icons/utensils/png_small/pastry_brush.png" width="36" alt="pastry brush" />
  <img src="icons/utensils/png_small/pastry_cutter.png" width="36" alt="pastry cutter" />
  <img src="icons/utensils/png_small/peeler.png" width="36" alt="peeler" />
  <img src="icons/utensils/png_small/pepper_mill.png" width="36" alt="pepper mill" />
  <img src="icons/utensils/png_small/pie_dish.png" width="36" alt="pie dish" />
  <img src="icons/utensils/png_small/pint_glass.png" width="36" alt="pint glass" />
  <img src="icons/utensils/png_small/piping_bag.png" width="36" alt="piping bag" />
  <img src="icons/utensils/png_small/pitcher.png" width="36" alt="pitcher" />
  <img src="icons/utensils/png_small/pizza_cutter.png" width="36" alt="pizza cutter" />
  <img src="icons/utensils/png_small/pot.png" width="36" alt="pot" />
  <img src="icons/utensils/png_small/ramekin.png" width="36" alt="ramekin" />
  <img src="icons/utensils/png_small/rice_cooker.png" width="36" alt="rice cooker" />
  <img src="icons/utensils/png_small/roasting_pan.png" width="36" alt="roasting pan" />
  <img src="icons/utensils/png_small/rolling_pin.png" width="36" alt="rolling pin" />
  <img src="icons/utensils/png_small/salad_spinner.png" width="36" alt="salad spinner" />
  <img src="icons/utensils/png_small/salt_shaker.png" width="36" alt="salt shaker" />
  <img src="icons/utensils/png_small/saucepan.png" width="36" alt="saucepan" />
  <img src="icons/utensils/png_small/saucer.png" width="36" alt="saucer" />
  <img src="icons/utensils/png_small/serrated_knife.png" width="36" alt="serrated knife" />
  <img src="icons/utensils/png_small/serving_fork.png" width="36" alt="serving fork" />
  <img src="icons/utensils/png_small/serving_spoon.png" width="36" alt="serving spoon" />
  <img src="icons/utensils/png_small/sheet_pan.png" width="36" alt="sheet pan" />
  <img src="icons/utensils/png_small/shot_glass.png" width="36" alt="shot glass" />
  <img src="icons/utensils/png_small/silicone_baking_mat.png" width="36" alt="silicone baking mat" />
  <img src="icons/utensils/png_small/silicone_spatula.png" width="36" alt="silicone spatula" />
  <img src="icons/utensils/png_small/skillet.png" width="36" alt="skillet" />
  <img src="icons/utensils/png_small/slotted_spoon.png" width="36" alt="slotted spoon" />
  <img src="icons/utensils/png_small/slow_cooker.png" width="36" alt="slow cooker" />
  <img src="icons/utensils/png_small/spoon.png" width="36" alt="spoon" />
  <img src="icons/utensils/png_small/stand_mixer.png" width="36" alt="stand mixer" />
  <img src="icons/utensils/png_small/steak_knife.png" width="36" alt="steak knife" />
  <img src="icons/utensils/png_small/stock_pot.png" width="36" alt="stock pot" />
  <img src="icons/utensils/png_small/strainer.png" width="36" alt="strainer" />
  <img src="icons/utensils/png_small/teacup.png" width="36" alt="teacup" />
  <img src="icons/utensils/png_small/teapot.png" width="36" alt="teapot" />
  <img src="icons/utensils/png_small/thermos.png" width="36" alt="thermos" />
  <img src="icons/utensils/png_small/toaster_oven.png" width="36" alt="toaster oven" />
  <img src="icons/utensils/png_small/toaster.png" width="36" alt="toaster" />
  <img src="icons/utensils/png_small/trivet.png" width="36" alt="trivet" />
  <img src="icons/utensils/png_small/tumbler.png" width="36" alt="tumbler" />
  <img src="icons/utensils/png_small/water_bottle.png" width="36" alt="water bottle" />
  <img src="icons/utensils/png_small/whisk.png" width="36" alt="whisk" />
  <img src="icons/utensils/png_small/wine_glass.png" width="36" alt="wine glass" />
  <img src="icons/utensils/png_small/wok.png" width="36" alt="wok" />
  <img src="icons/utensils/png_small/wooden_spoon.png" width="36" alt="wooden spoon" />
  <img src="icons/utensils/png_small/zester.png" width="36" alt="zester" />
</p>

### [`icons/dishes`](icons/dishes) · Popular meals (74)

<p>
  <img src="icons/dishes/png_small/apple_pie.png" width="36" alt="apple pie" />
  <img src="icons/dishes/png_small/baba_ganoush.png" width="36" alt="baba ganoush" />
  <img src="icons/dishes/png_small/baked_potato.png" width="36" alt="baked potato" />
  <img src="icons/dishes/png_small/banana_split.png" width="36" alt="banana split" />
  <img src="icons/dishes/png_small/bbq.png" width="36" alt="bbq" />
  <img src="icons/dishes/png_small/beef_bourguignon.png" width="36" alt="beef bourguignon" />
  <img src="icons/dishes/png_small/biryani.png" width="36" alt="biryani" />
  <img src="icons/dishes/png_small/buffalo_wings.png" width="36" alt="buffalo wings" />
  <img src="icons/dishes/png_small/burrito.png" width="36" alt="burrito" />
  <img src="icons/dishes/png_small/butter_chicken.png" width="36" alt="butter chicken" />
  <img src="icons/dishes/png_small/caesar_salad.png" width="36" alt="caesar salad" />
  <img src="icons/dishes/png_small/caprese_salad.png" width="36" alt="caprese salad" />
  <img src="icons/dishes/png_small/ceviche.png" width="36" alt="ceviche" />
  <img src="icons/dishes/png_small/cheeseburger.png" width="36" alt="cheeseburger" />
  <img src="icons/dishes/png_small/chiles_rellenos.png" width="36" alt="chiles rellenos" />
  <img src="icons/dishes/png_small/chili_con_carne.png" width="36" alt="chili con carne" />
  <img src="icons/dishes/png_small/chow_mein.png" width="36" alt="chow mein" />
  <img src="icons/dishes/png_small/chowder.png" width="36" alt="chowder" />
  <img src="icons/dishes/png_small/cornbread.png" width="36" alt="cornbread" />
  <img src="icons/dishes/png_small/curry.png" width="36" alt="curry" />
  <img src="icons/dishes/png_small/eggs_benedict.png" width="36" alt="eggs benedict" />
  <img src="icons/dishes/png_small/empanadas.png" width="36" alt="empanadas" />
  <img src="icons/dishes/png_small/enchiladas.png" width="36" alt="enchiladas" />
  <img src="icons/dishes/png_small/fajitas.png" width="36" alt="fajitas" />
  <img src="icons/dishes/png_small/fettuccine_pasta.png" width="36" alt="fettuccine pasta" />
  <img src="icons/dishes/png_small/fish_and_chips.png" width="36" alt="fish and chips" />
  <img src="icons/dishes/png_small/fish_curry.png" width="36" alt="fish curry" />
  <img src="icons/dishes/png_small/french_fries.png" width="36" alt="french fries" />
  <img src="icons/dishes/png_small/fried_chicken.png" width="36" alt="fried chicken" />
  <img src="icons/dishes/png_small/fried_rice.png" width="36" alt="fried rice" />
  <img src="icons/dishes/png_small/gazpacho.png" width="36" alt="gazpacho" />
  <img src="icons/dishes/png_small/grilled_cheese.png" width="36" alt="grilled cheese" />
  <img src="icons/dishes/png_small/hamburger.png" width="36" alt="hamburger" />
  <img src="icons/dishes/png_small/hot_dog.png" width="36" alt="hot dog" />
  <img src="icons/dishes/png_small/hummus.png" width="36" alt="hummus" />
  <img src="icons/dishes/png_small/kebab.png" width="36" alt="kebab" />
  <img src="icons/dishes/png_small/lasagna.png" width="36" alt="lasagna" />
  <img src="icons/dishes/png_small/lobster_roll.png" width="36" alt="lobster roll" />
  <img src="icons/dishes/png_small/mac_and_cheese.png" width="36" alt="mac and cheese" />
  <img src="icons/dishes/png_small/margherita_pizza.png" width="36" alt="margherita pizza" />
  <img src="icons/dishes/png_small/minestrone.png" width="36" alt="minestrone" />
  <img src="icons/dishes/png_small/miso_soup.png" width="36" alt="miso soup" />
  <img src="icons/dishes/png_small/okonomiyaki.png" width="36" alt="okonomiyaki" />
  <img src="icons/dishes/png_small/onion_rings.png" width="36" alt="onion rings" />
  <img src="icons/dishes/png_small/osso_buco.png" width="36" alt="osso buco" />
  <img src="icons/dishes/png_small/pad_thai.png" width="36" alt="pad thai" />
  <img src="icons/dishes/png_small/paella.png" width="36" alt="paella" />
  <img src="icons/dishes/png_small/pancakes.png" width="36" alt="pancakes" />
  <img src="icons/dishes/png_small/panna_cotta.png" width="36" alt="panna cotta" />
  <img src="icons/dishes/png_small/pho.png" width="36" alt="pho" />
  <img src="icons/dishes/png_small/pizza.png" width="36" alt="pizza" />
  <img src="icons/dishes/png_small/poke_bowl.png" width="36" alt="poke bowl" />
  <img src="icons/dishes/png_small/quesadilla.png" width="36" alt="quesadilla" />
  <img src="icons/dishes/png_small/quiche.png" width="36" alt="quiche" />
  <img src="icons/dishes/png_small/ramen.png" width="36" alt="ramen" />
  <img src="icons/dishes/png_small/ratatouille.png" width="36" alt="ratatouille" />
  <img src="icons/dishes/png_small/risotto.png" width="36" alt="risotto" />
  <img src="icons/dishes/png_small/roast_chicken.png" width="36" alt="roast chicken" />
  <img src="icons/dishes/png_small/sashimi.png" width="36" alt="sashimi" />
  <img src="icons/dishes/png_small/satay.png" width="36" alt="satay" />
  <img src="icons/dishes/png_small/shakshuka.png" width="36" alt="shakshuka" />
  <img src="icons/dishes/png_small/shawarma.png" width="36" alt="shawarma" />
  <img src="icons/dishes/png_small/shepherd_s_pie.png" width="36" alt="shepherd s pie" />
  <img src="icons/dishes/png_small/soba_noodles.png" width="36" alt="soba noodles" />
  <img src="icons/dishes/png_small/sukiyaki.png" width="36" alt="sukiyaki" />
  <img src="icons/dishes/png_small/sushi.png" width="36" alt="sushi" />
  <img src="icons/dishes/png_small/tacos.png" width="36" alt="tacos" />
  <img src="icons/dishes/png_small/tagine.png" width="36" alt="tagine" />
  <img src="icons/dishes/png_small/tamales.png" width="36" alt="tamales" />
  <img src="icons/dishes/png_small/tempura.png" width="36" alt="tempura" />
  <img src="icons/dishes/png_small/tom_kha_gai.png" width="36" alt="tom kha gai" />
  <img src="icons/dishes/png_small/waffles.png" width="36" alt="waffles" />
  <img src="icons/dishes/png_small/wiener_schnitzel.png" width="36" alt="wiener schnitzel" />
  <img src="icons/dishes/png_small/yorkshire_pudding.png" width="36" alt="yorkshire pudding" />
</p>

### [`icons/beverages`](icons/beverages) · Drinks, coffee, cocktails (97)

<p>
  <img src="icons/beverages/png_small/7_up.png" width="36" alt="7 up" />
  <img src="icons/beverages/png_small/almond_milk.png" width="36" alt="almond milk" />
  <img src="icons/beverages/png_small/americano.png" width="36" alt="americano" />
  <img src="icons/beverages/png_small/aperol_spritz.png" width="36" alt="aperol spritz" />
  <img src="icons/beverages/png_small/apple_juice.png" width="36" alt="apple juice" />
  <img src="icons/beverages/png_small/arnold_palmer.png" width="36" alt="arnold palmer" />
  <img src="icons/beverages/png_small/beer.png" width="36" alt="beer" />
  <img src="icons/beverages/png_small/black_coffee.png" width="36" alt="black coffee" />
  <img src="icons/beverages/png_small/black_tea.png" width="36" alt="black tea" />
  <img src="icons/beverages/png_small/bloody_mary.png" width="36" alt="bloody mary" />
  <img src="icons/beverages/png_small/bubble_tea.png" width="36" alt="bubble tea" />
  <img src="icons/beverages/png_small/cappuccino.png" width="36" alt="cappuccino" />
  <img src="icons/beverages/png_small/chai_latte.png" width="36" alt="chai latte" />
  <img src="icons/beverages/png_small/champagne.png" width="36" alt="champagne" />
  <img src="icons/beverages/png_small/chocolate_milk.png" width="36" alt="chocolate milk" />
  <img src="icons/beverages/png_small/cider.png" width="36" alt="cider" />
  <img src="icons/beverages/png_small/club_soda.png" width="36" alt="club soda" />
  <img src="icons/beverages/png_small/coca_cola.png" width="36" alt="coca cola" />
  <img src="icons/beverages/png_small/coconut_water.png" width="36" alt="coconut water" />
  <img src="icons/beverages/png_small/cold_brew_coffee.png" width="36" alt="cold brew coffee" />
  <img src="icons/beverages/png_small/cortado.png" width="36" alt="cortado" />
  <img src="icons/beverages/png_small/cosmopolitan.png" width="36" alt="cosmopolitan" />
  <img src="icons/beverages/png_small/cranberry_juice.png" width="36" alt="cranberry juice" />
  <img src="icons/beverages/png_small/cream_soda.png" width="36" alt="cream soda" />
  <img src="icons/beverages/png_small/daiquiri.png" width="36" alt="daiquiri" />
  <img src="icons/beverages/png_small/dr_pepper.png" width="36" alt="dr pepper" />
  <img src="icons/beverages/png_small/eggnog.png" width="36" alt="eggnog" />
  <img src="icons/beverages/png_small/energy_drink.png" width="36" alt="energy drink" />
  <img src="icons/beverages/png_small/espresso.png" width="36" alt="espresso" />
  <img src="icons/beverages/png_small/fanta.png" width="36" alt="fanta" />
  <img src="icons/beverages/png_small/flat_white.png" width="36" alt="flat white" />
  <img src="icons/beverages/png_small/french_press_coffee.png" width="36" alt="french press coffee" />
  <img src="icons/beverages/png_small/fruit_punch.png" width="36" alt="fruit punch" />
  <img src="icons/beverages/png_small/gatorade.png" width="36" alt="gatorade" />
  <img src="icons/beverages/png_small/gin_and_tonic.png" width="36" alt="gin and tonic" />
  <img src="icons/beverages/png_small/ginger_ale.png" width="36" alt="ginger ale" />
  <img src="icons/beverages/png_small/ginger_beer.png" width="36" alt="ginger beer" />
  <img src="icons/beverages/png_small/grape_juice.png" width="36" alt="grape juice" />
  <img src="icons/beverages/png_small/green_juice.png" width="36" alt="green juice" />
  <img src="icons/beverages/png_small/green_smoothie.png" width="36" alt="green smoothie" />
  <img src="icons/beverages/png_small/green_tea.png" width="36" alt="green tea" />
  <img src="icons/beverages/png_small/horchata.png" width="36" alt="horchata" />
  <img src="icons/beverages/png_small/hot_chocolate.png" width="36" alt="hot chocolate" />
  <img src="icons/beverages/png_small/iced_coffee.png" width="36" alt="iced coffee" />
  <img src="icons/beverages/png_small/iced_tea.png" width="36" alt="iced tea" />
  <img src="icons/beverages/png_small/ipa_beer.png" width="36" alt="ipa beer" />
  <img src="icons/beverages/png_small/irish_coffee.png" width="36" alt="irish coffee" />
  <img src="icons/beverages/png_small/kefir.png" width="36" alt="kefir" />
  <img src="icons/beverages/png_small/kombucha.png" width="36" alt="kombucha" />
  <img src="icons/beverages/png_small/kvass.png" width="36" alt="kvass" />
  <img src="icons/beverages/png_small/latte.png" width="36" alt="latte" />
  <img src="icons/beverages/png_small/lemonade.png" width="36" alt="lemonade" />
  <img src="icons/beverages/png_small/long_island_iced_tea.png" width="36" alt="long island iced tea" />
  <img src="icons/beverages/png_small/macchiato.png" width="36" alt="macchiato" />
  <img src="icons/beverages/png_small/mai_tai.png" width="36" alt="mai tai" />
  <img src="icons/beverages/png_small/margarita.png" width="36" alt="margarita" />
  <img src="icons/beverages/png_small/martini.png" width="36" alt="martini" />
  <img src="icons/beverages/png_small/matcha_latte.png" width="36" alt="matcha latte" />
  <img src="icons/beverages/png_small/mead.png" width="36" alt="mead" />
  <img src="icons/beverages/png_small/milk.png" width="36" alt="milk" />
  <img src="icons/beverages/png_small/milkshake.png" width="36" alt="milkshake" />
  <img src="icons/beverages/png_small/mineral_water.png" width="36" alt="mineral water" />
  <img src="icons/beverages/png_small/mocha.png" width="36" alt="mocha" />
  <img src="icons/beverages/png_small/mojito.png" width="36" alt="mojito" />
  <img src="icons/beverages/png_small/monster_energy.png" width="36" alt="monster energy" />
  <img src="icons/beverages/png_small/mountain_dew.png" width="36" alt="mountain dew" />
  <img src="icons/beverages/png_small/mulled_wine.png" width="36" alt="mulled wine" />
  <img src="icons/beverages/png_small/negroni.png" width="36" alt="negroni" />
  <img src="icons/beverages/png_small/oat_milk.png" width="36" alt="oat milk" />
  <img src="icons/beverages/png_small/orange_juice.png" width="36" alt="orange juice" />
  <img src="icons/beverages/png_small/pale_ale.png" width="36" alt="pale ale" />
  <img src="icons/beverages/png_small/pepsi.png" width="36" alt="pepsi" />
  <img src="icons/beverages/png_small/prosecco.png" width="36" alt="prosecco" />
  <img src="icons/beverages/png_small/protein_shake.png" width="36" alt="protein shake" />
  <img src="icons/beverages/png_small/red_bull.png" width="36" alt="red bull" />
  <img src="icons/beverages/png_small/red_wine.png" width="36" alt="red wine" />
  <img src="icons/beverages/png_small/root_beer.png" width="36" alt="root beer" />
  <img src="icons/beverages/png_small/rum_and_coke.png" width="36" alt="rum and coke" />
  <img src="icons/beverages/png_small/sake.png" width="36" alt="sake" />
  <img src="icons/beverages/png_small/sangria.png" width="36" alt="sangria" />
  <img src="icons/beverages/png_small/smoothie.png" width="36" alt="smoothie" />
  <img src="icons/beverages/png_small/soju.png" width="36" alt="soju" />
  <img src="icons/beverages/png_small/sparkling_water.png" width="36" alt="sparkling water" />
  <img src="icons/beverages/png_small/sprite.png" width="36" alt="sprite" />
  <img src="icons/beverages/png_small/still_water.png" width="36" alt="still water" />
  <img src="icons/beverages/png_small/stout.png" width="36" alt="stout" />
  <img src="icons/beverages/png_small/sweet_tea.png" width="36" alt="sweet tea" />
  <img src="icons/beverages/png_small/thai_iced_tea.png" width="36" alt="thai iced tea" />
  <img src="icons/beverages/png_small/tomato_juice.png" width="36" alt="tomato juice" />
  <img src="icons/beverages/png_small/tonic_water.png" width="36" alt="tonic water" />
  <img src="icons/beverages/png_small/vodka_tonic.png" width="36" alt="vodka tonic" />
  <img src="icons/beverages/png_small/whiskey_sour.png" width="36" alt="whiskey sour" />
  <img src="icons/beverages/png_small/whiskey.png" width="36" alt="whiskey" />
  <img src="icons/beverages/png_small/white_russian.png" width="36" alt="white russian" />
  <img src="icons/beverages/png_small/white_wine.png" width="36" alt="white wine" />
  <img src="icons/beverages/png_small/wine.png" width="36" alt="wine" />
  <img src="icons/beverages/png_small/yerba_mate.png" width="36" alt="yerba mate" />
</p>

<!-- readme-previews:end -->

Each pack has:

- `svg/*.svg`
- `png_small/` (64px)
- `png_medium/` (256px)
- `png_big/` (512px)

[`icons/meta.json`](icons/meta.json) lists sync time and counts. Previews above are 36px PNG; source **SVG** files are under each pack’s `svg/` folder.

## License

**CC BY 4.0**: commercial use OK with attribution. See [LICENSE](LICENSE) and [foodiconpack.com/license](https://foodiconpack.com/license).

```
Icons by Food Icon Pack (https://foodiconpack.com), CC BY 4.0
```

## Download

- **Zip (SVG + PNG):** [Latest release](https://github.com/michaelbollin/food-icons/releases/latest/download/food-icon-pack-free-classic.zip)
- **Figma Community:** [Free Classic Food Icons (CC BY 4.0)](https://www.figma.com/community/file/1677081129527302796)
- **Browse & search:** [foodiconpack.com/free-food-icons](https://foodiconpack.com/free-food-icons) (links back to this repo)

## More free icon sets

Same outline style and the same CC BY 4.0 license:

- **[Health & Beauty Icons](https://github.com/michaelbollin/health-beauty-icons)**: 100+ icons for dentistry, clinics, hospitals, spas, hair salons and nutrition. Browse on [healthbeautyicons.com/free-health-icons](https://healthbeautyicons.com/free-health-icons).

  <p>
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/dentistry/png_small/braces.png" width="36" alt="braces" />
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/clinic/png_small/blood_pressure.png" width="36" alt="blood pressure" />
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/hospital/png_small/defibrillator.png" width="36" alt="defibrillator" />
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/beauty/png_small/bath_bomb.png" width="36" alt="bath bomb" />
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/hair-salon/png_small/hair_clippers.png" width="36" alt="hair clippers" />
    <img src="https://raw.githubusercontent.com/michaelbollin/health-beauty-icons/main/icons/nutrition/png_small/breakfast.png" width="36" alt="breakfast" />
  </p>

- **[Trade Icons](https://github.com/michaelbollin/sector-icons)**: 120 icons for plumbers, electricians, HVAC, cleaning, landscaping, auto repair and more trades. Browse on [sectoricons.com/free-trade-icons](https://sectoricons.com/free-trade-icons).

  <p>
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/plumber/png_small/pipe_wrench.png" width="36" alt="pipe wrench" />
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/electrician/png_small/multimeter.png" width="36" alt="multimeter" />
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/hvac-technician/png_small/furnace.png" width="36" alt="furnace" />
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/house-cleaning/png_small/spray_bottle.png" width="36" alt="spray bottle" />
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/landscaper/png_small/leaf_blower.png" width="36" alt="leaf blower" />
    <img src="https://raw.githubusercontent.com/michaelbollin/sector-icons/main/icons/plumber/png_small/plunger.png" width="36" alt="plunger" />
  </p>

## Contact

[foodiconpack.com/contact](https://foodiconpack.com/contact)

Premium illustrated packs are sold on [foodiconpack.com](https://foodiconpack.com/) and are not part of this repository.

<p>
  <img src="https://foodiconpack.com/icons/cartoon/ingredients/png_medium/apple.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/pastel/ingredients/png_medium/avocado.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/bold/beverages/png_medium/espresso.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/pinky/dishes/png_medium/sushi.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/playful/dishes/png_medium/tacos.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/reggae/beverages/png_medium/beer.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/cartoon/beverages/png_medium/bubble_tea.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/pastel/dishes/png_medium/pizza.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/bold/utensils/png_medium/chef_knife.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/pinky/beverages/png_medium/mojito.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/playful/ingredients/png_medium/strawberry.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/reggae/dishes/png_medium/curry.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/polish-regional-dishes/png_medium/pierogi.png" width="72" alt="" />
  <img src="https://foodiconpack.com/icons/german-regional-dishes/png_medium/currywurst.png" width="72" alt="" />
</p>
