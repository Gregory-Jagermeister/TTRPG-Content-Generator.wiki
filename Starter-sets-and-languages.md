# Starter sets and languages

Starter sets are ready-made name generators. Add them with **Add a starter set** (command palette, or **Settings › Custom generators**): type a race to find its set, or pick **Add all starter sets**. Each set becomes a normal note in your generator folder, so you can change any word. A note that's already there is never overwritten.

## Fantasy peoples

| Set | Key | For |
|---|---|---|
| Catfolk names | `@Catfolk` | Catfolk |
| Cave person names | `@CavePerson` | Cave person |
| Draconic names | `@Draconic` | Dragon, Kobold |
| Dwarvish names | `@Dwarvish` | Dwarf |
| Elemental Air names | `@ElementalAir` | Sylph |
| Elemental Earth names | `@ElementalEarth` | Oread |
| Elemental Fire names | `@ElementalFire` | Ifrit |
| Elemental Water names | `@ElementalWater` | Undine |
| Elvish names | `@Elvish` | Elf, High elf, Dark elf, Drow |
| Fey names | `@Fey` | Fairy, High fairy |
| Half-Elvish names | `@HalfElvish` | Half-elf |
| Half-Orc names | `@HalfOrc` | Half-orc |
| Kohrog names | `@Kohrog` | Orc, Ogre, Goblin, Hobgoblin |
| Planar | `@Planar` | Light and Dark together |
| Planar: Light | `@PlanarLight` | Angel, Aasimar |
| Planar: Dark | `@PlanarDark` | Demon, Half demon, Tiefling |
| Ratfolk names | `@Ratfolk` | Ratfolk |
| Shadow names | `@Shadow` | Fetchling |
| Small folk names | `@SmallFolk` | Halfling, Gnome |
| Tengu names | `@Tengu` | Tengu |

**How the names are made:** a **first name** learned from the language's words (new each time, in its style) and a **family name** from two roots with meanings chosen to suit the people. Dwarves, for example, use land and war: *Nöndtrind*, stone-helmet. Add `Meaning` to the key for the meaning: `@DwarvishMeaning` gives *Durak Nöndtrind (stone-helmet)*.

**Half-elves and half-orcs** roll one of three upbringings: raised among their own kind, by a human relative (an English family name built from the meanings) or by an elf or orc relative.

## Human cultures

| Set | Key | Family names | Meanings |
|---|---|---|---|
| Human (English and British) | `@HumanEnglish` | -son, Mac-, Fitz-, O', or a place (root + -ton, -ford…) | yes |
| Human (Germanic) | `@HumanGermanic` | a place (root + -berg, -stein…), "von" for nobles | yes |
| Human (French) | `@HumanFrench` | a father's name made "little" (-eau, -el…), or "de" + a name | no |
| Human (Hispanic and Romance) | `@HumanHispanic` | -ez, -es, Italian forms, or "de" + a name | no |
| Human (Scandinavian) | `@HumanScandinavian` | -sen, -sson, -dóttir, or nature words | yes |
| Human (Slavic) | `@HumanSlavic` | -ov/-ova, -ovic, -enko, -ski/-ska | no |
| Human (Middle Eastern) | `@HumanMiddleEastern` | bin/bint, -oglu, -zadeh, -ian, Al- | no |
| Human (South Asian) | `@HumanSouthAsian` | a family surname, -ani, -putra | no |
| Human (Japanese) | `@HumanJapanese` | two parts with meanings (stone-river) | yes |
| Human (Korean, Chinese and Vietnamese) | `@HumanEastAsian` | surnames kept with their culture | no |

Human sets mix **real first names** with new ones made in the same style, so a batch gives familiar names and fresh ideas. Each set's note has a **Name** list: every row says how a full name is built (first-name list + family-name list), and weights like `| 2` set how often. Change those rows to change the mix.

## Make your own language set

Copy any set and change its words, or start from the **Example naming kit** note. A conlang tool such as Vulgarlang can make word lists to use as samples for a `(learn)` list and as `word = meaning` rows. See [[Writing generators]].

## Credits

- Languages designed by Gregory-Jagermeister and generated with Vulgarlang (<https://www.vulgarlang.com>).
- Human first names: US Social Security Administration baby-name data (<https://www.ssa.gov/oact/babynames/>, public domain). Surname parts collected by Gregory-Jagermeister.
