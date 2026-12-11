# Charoite enchantment prediction for Fabric 26.3

This patch adds support for the charoite fuel in Mielon's The Sift 1.1.2 to
[ClientCommands](https://github.com/Earthcomputer/clientcommands) 2.16.2.

## Installation

Install Fabric Loader 0.19.5 or newer, Fabric API for Minecraft 26.3, and Mielon's The Sift 1.1.2.
Replace the old ClientCommands jar in your mods folder with
`clientcommands-2.16.2-fabric-charoite-fix.jar` from the
[Fabric charoite fix release](https://github.com/clature76-source/clientcommands-mod-26.3/releases/tag/v2.16.2-fabric-charoite-fix).
The release bundles `betterconfig`, `clientarguments`, and `simplewaypoints`.

## Prediction

The Sift adds 20 to the displayed level requirement for each active offer and raises the result's
level by one for enchantments with more than one level. The table still rolls each enchantment from
the original cost. The server may send the original costs before the adjusted costs. Once the seed
is cracked and the table position is known, the overlay calculates the original cost from the seed
and bookshelf count so this intermediate update cannot reduce the predicted level.

Select charoite explicitly when searching from chat. For example, to simulate a gold sword with
Sharpness VI, run:

```text
/cenchant --simulate --charoite golden_sword with sharpness 6
```

The search filters on the original level requirement, so a roll at 30 can match the offer shown at
50. The result tells you to put charoite in the fuel slot for the target item. Enchantments such as
Silk Touch stay at level I. The regular overlay and lapis search also work without The Sift.

## Building

Apply `fabric-charoite.patch` to upstream ClientCommands at commit `5eb08cc` and build with Java 25.

```sh
git clone https://github.com/Earthcomputer/clientcommands
cd clientcommands
git checkout 5eb08cc814cd28c266f115e90664dc48886e859f
git apply /path/to/fabric-charoite.patch
./gradlew build
```

The patch applies cleanly to that commit and reproduces the tested source tree. The release JAR was
packaged by recompiling the changed classes with Java 25 because the offline Gradle cache lacked a
build dependency.

## Verification

Six game cases compared the ClientCommands prediction with the enchantments applied by Minecraft
26.3 Fabric's integrated server. They covered Sharpness V and VI with charoite, lapis, Silk Touch I,
and running without The Sift. The Sharpness V case also replayed the intermediate unboosted cost.
The `/cenchant --simulate --charoite` example returned Sharpness VI on the third offer with 15
bookshelves.

## Licence

LGPL-3.0-or-later, as in the original ClientCommands project. Mielon's The Sift is distributed
separately by its author.
