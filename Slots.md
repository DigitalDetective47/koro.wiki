Slots are this package's gateway to the world. The `Slot` class has two abstract methods: `load` and `save`. These are analogous to the `read` and `write` operations on files, excluding seeking as it doesn't apply to this type of data. The `load` method retrieves the stage in the slot, returning `None` if the slot is empty. The `save` method takes a stage and saves it to the slot. If `None` is provided, the slot is emptied. An empty slot is falsey, and a non&hyphen;empty slot is truthy.

This package includes several types of slots for general utility and interfacing with the game.

# `XmlSlot`

A basic slot that stores the level as an XML document. Its file location is contained in the `path` attribute. Due to the simple nature of `XmlSlot` as an abstraction of a basic file I/O, it also contains `serialize` and `deserialize` static methods to parse arbitrary sequences of bytes. Empty slots show the abscence of a file at the specified path.

# `BinSlot`

Similar to `XmlSlot`, although it applies a binary compression algorithm. The files that these slots generate are indistinguishable from those within the `data` directory of the game. This makes the format ideal for creating hacks, as these can be dragged&hyphen;and&hyphen;dropped over existing levels. Alongside the `serialize` and `deserialize` methods, `BinSlot` also has `compress` and `decompress` which applies only the binary compression algorithm.

# `SaveSlot`

This slot is contained within a save file's custom levels. It has a `path`, which is the path to the save file (the folder containing `banner.bin`), a `page`, which is one of `EditorPage.ORIGINAL`, `EditorPage.FRIEND`, or `EditorPage.HUDSON`, and an `index`, which is its numeric position from 1 to 20. Hudson 01-05 read from disc when played, so writes to these slots have no effect. Instantiating one of these slots will cause a warning.

## `get_slots`

_This method is deprecated since 2.0.3_

Calling this method on a save file yields a structure containing all of its slots.