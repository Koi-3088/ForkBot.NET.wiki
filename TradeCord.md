My dumbest and messiest project so far. Users can "catch" wild Pokémon, breed random or specific eggs, check various lists, gift their "catches" to others, and trade their "catches" to Sword and Shield.

**Commands:**

**`$catch / $k`** - Will "catch" a random Pokémon with an optional (but highly recommended) cool down.

**`$tc <catch id> / $tc <link code> <catch id>`** - Trade a catch. File will be moved to a backup folder just in case.

**`$tis <OT Name> <OT Gender (Male or Female)> <6 digit TID> <4 digit SID>`** - Set custom trainer info.

**`$ti`** - Display currently set trainer info.

**`$list <name/shinies> / $l <name/shinies>`** - Displays a list of specific species or a list of shinies a user has.

**`$dc`** - Display daycare.

**`$dc w <catch id or "all"> / $dc withdraw <catch id or "all">`** - Withdraw a specific Pokémon from daycare, or withdraw everything.

**`$dc d <catch id> / $dc deposit <catch id>`** - Deposit a specific Pokémon to daycare.

**`$release <catch id> / $r <catch id>`** - Release a specific Pokémon. File will be deleted.

**`$massrelease / $mr`** - Will release everything that's not shiny, not a Ditto, and not in daycare. Files will be deleted.

**`$info <catch id> / $i <catch id>`** - Displays a Showdown set for a specific Pokémon.

**`$gift <catch id> <@user> / $g <catch id> <@user>`** - Gift a Pokémon to another user.


**Note on daycare:** You can deposit two Dittos to "breed" random Pokémon, a Ditto and a base evolution Pokémon that can be an egg, or two base evolutions that can be eggs to "breed" specific Pokémon. Both parents have a 50% chance to pass their ball, and egg shiny chance is increased if both parents are shiny. I know, none of this makes sense.

Some command examples: `$list Tapu Lele`, `$list Vulpix-Alola`, `$tis Koi Male 123456 1234`, `$g 100 @SomeUser`.