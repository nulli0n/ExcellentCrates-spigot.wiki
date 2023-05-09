This page will help you to understand how actually reward chances are work in the **ExcellentCrates** plugin.

**Things you should know:**
* Reward "chance", technically, is a "weight". It can be any number you wish.
* Reward chances does **not** have to be up to 100%. Sum of all chances will define that 100% value.
* Each reward chance will have a real chance as follows: `(reward chance) / (chances sum)`

**Algorhythm Example:**
1. Let's say we have 3 rewards in a crate: **Apple 10%**, **Melon 25%** and **Pumpkin 30%**.
2. Sum of their chances are **65** (10 + 25 + 30).
3. Real chance for each reward is `chance / sum`, so 15% for apple (10 / 65), 39% for melon, and 46% for punpkin.
4. If you sum up these values, you will have 100% in total: **15 + 39 + 46 = 100**.
5. Then, the plugin loops for each reward, rolls a random number from **0.01** to **1.0** and multiplies it by total weight.
6. If final value is greater or equal to reward chance, that reward will be rolled out.

**Reward Rarities**

The same alhorhythm is applicable for reward rarity chances (the ones in **rarity.yml**). When you open a crate, it will roll a rarity first, and then roll a reward with that rarity.

If you want to disable rarity feature, simply leave only one rarity in the config and remove all their placeholders from GUIs and messages.