# Build a village

Make a whole village as linked notes in one go: a village note, three buildings and an owner for each, in a new folder under `Villages`. The village's wealth and main race are passed into every building and owner, so they match.

It's an example of building connected parts of a world from small generators. Copy the idea for anything: a ship and its crew, a dungeon and its rooms, a guild and its members.

## What you need

- The **Templater** plugin, with a templates folder set in its settings.
- The village example: run **Add the village example** from the command palette. It adds three generators to your generator folder (in `Village example`):
  - **Example village** (`@ExampleVillage`): a name, wealth and main race.
  - **Example building** (`@ExampleBuilding`): an inn, shop or temple; it takes the village's wealth and race.
  - **Example owner** (`@ExampleOwner`): named from the starter set for their race (it adds Dwarvish, Elvish and Human (English) if you don't have them).

Each works on its own with `@`, too. Their words ("Wealth word high", "Shop A") are placeholders: replace them with your own and every village changes.

## The script

1. In your **Templater templates folder**, make a new note called `Build a village`.
2. Copy everything in the box below into it.
3. In any note, run **Templater: Open insert template modal** and pick **Build a village**.

The notes are made, and a link to the new village goes where your cursor was.

> Keep this note in the templates folder. If Templater's "Trigger Templater on new file creation" is on, a note with this code anywhere else runs as soon as it's created.

```
<%*
const fcg = tp.app.plugins.plugins["fantasy-content-generator"]?.api;
if (!fcg) {
  new Notice("Turn on the TTRPG Content Generator plugin first.");
} else {
  const vault = tp.app.vault;
  const village = fcg.generateData("ExampleVillage");
  const { wealth, race, name } = village.values;
  const clean = (s) => String(s).replace(/^#+\s*/, "").replace(/[\\/:*?"<>|#^[\]]/g, "").trim() || "Untitled";
  const root = "Villages";
  if (!vault.getAbstractFileByPath(root)) await vault.createFolder(root);
  let folder = root + "/" + clean(name);
  for (let n = 2; vault.getAbstractFileByPath(folder); n++) folder = root + "/" + clean(name) + " " + n;
  await vault.createFolder(folder);
  const taken = new Set();
  const unique = (base) => {
    let f = clean(base);
    for (let n = 2; taken.has(f) || vault.getAbstractFileByPath(folder + "/" + f + ".md"); n++) f = clean(base) + " " + n;
    taken.add(f);
    return f;
  };
  const villageNote = unique(name);
  const links = [];
  for (let i = 0; i < 3; i++) {
    const b = fcg.generateData("ExampleBuilding", { wealth, race });
    const o = fcg.generateData("ExampleOwner", { race });
    const buildingNote = unique(b.text.split("\n")[0]);
    const ownerNote = unique(o.values.name);
    await vault.create(folder + "/" + buildingNote + ".md", b.text + "\n\nOwner: [[" + ownerNote + "]]\nVillage: [[" + villageNote + "]]\n");
    await vault.create(folder + "/" + ownerNote + ".md", o.text + "\n\nWorks at: [[" + buildingNote + "]]\n");
    links.push("- [[" + buildingNote + "]] (owner: [[" + ownerNote + "]])");
  }
  await vault.create(folder + "/" + villageNote + ".md", village.text + "\n\n## Buildings\n" + links.join("\n") + "\n");
  tR += "[[" + villageNote + "]]";
}
%>
```

## How it works

1. `generateData("ExampleVillage")` makes a village and gives back its text and the values it picked: `name`, `wealth`, `race`.
2. For each building, `generateData("ExampleBuilding", { wealth, race })` passes those in. Inside the building generator, `{$wealth ?= 1d100}` keeps the passed wealth (and rolls its own when you use `@ExampleBuilding` alone).
3. The building's first line is its name, so it becomes the note's name. The owner's `$name` names theirs.
4. Each note links to the others, and the village note lists its buildings.

Nothing re-rolls later: these are ordinary notes, yours to edit. See [[API for scripts]] for `generateData`.
