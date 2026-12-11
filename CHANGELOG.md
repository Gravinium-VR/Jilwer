# Changelog

## [0.5.2](https://github.com/Gravinium-VR/Jilwer/releases/tag/0.5.2) - 2026-12-11

### Notes

- Build fail bc of ref tags being messed up. Just brute forcing it with a new
version. (One more time for good luck)

## [0.5.0]() - 2026-12-11

### Notes

- Rewrote a single piece of code since I believe it was AI generated during
early development. Simply replaced with an equivalent piece of code.

### Added

### Changed

### Removed

- ObjectPoolSpawner was removed since it did not work. May go back and try to
get it working, but I'm not sure.
- Event attribute removed, not used.

## [0.4.0](https://github.com/Gravinium-VR/Jilwer/releases/tag/0.4.0) - 2026-11-05

### Notes

- Major milestone as this version adds the working Jilwer compiler. It is still
limited, but it's a great start.
- Constructors have partial support and may stay as such. Only use the `new`
keyword in methods.
- Fixed asmdefs so now it's `Gravinium.Jilwer` and `Gravinium.Jilwer.Editor`.

### Added

- ArrayList constructor `public ArrayList(int size = DefaultCapacity)`
- ArrayList Methods
  - `ToArray` - Returns the list as an array.
  - `SetResizeIncreasePercent` - Changes resize percent, default 0.5 (50% inc)
  - `Set` - Replaces the object at the specified index.
  - `Contains` - Returns true of an object is found in the list.
  - `TrimToSize` - Sets the capacity to the length of the list.
  - `Clear` - Empties the list.
  - `IsEmpty` - Returns true of the list is empty.
  - `Destroy` - Destroys the GameObject (mem/scene cleanup)
- `JilwerIntrinsic` - Not currently used (old system that may be reused)
- VectorMath Methods
  - `Abs` - Each components absolute value.
  - `Max` - Max of each component between two Vectors.
  - `Min` - Min of each component between two Vectors.
- SDFMath Methods
  - `SDSphere` - Returns distance from sphere surface.
  - `SDBox` - Returns distance from box surface.
- ArrayMath Methods
  - `Index2DTo1D`, `Index3DTo1D`, `Index1DTo2D`, `Index1DTo3D` - Converts
between index of different array ranks.
- `ObjectPoolSpawner` - Spawns copies of an object that attach to a
`VRCObjectPool`.
- NetworkUtilities methods
  - `SetOwner` - Sets a player to be the owner of an object.
  - `TakeOwner` - Sets the local player to be the owner of an object.

### Changed

- ArrayList Methods
  - `Insert(object item, int index)` is now `Add(int index, object item)`.

### Removed

- `ArrayList.New` - Use constructors now.

## [0.3.0](https://github.com/Gravinium-VR/Jilwer/releases/tag/0.3.0) - 2026-07-05

### Notes

- `Gravinium.Jilwer.Core.Collections` is now `Gravinium.Jilwer.Collections`

### Added

### Changed

- `Gravinium.Jilwer.Core.Collections` is now moved one level up and has its own
   asmdef to work with.
- Help menu now lives under Tools submenu.

### Removed

## [0.2.0](https://github.com/Gravinium-VR/Jilwer/releases/tag/0.2.0) - 2026-06-05

### Notes

- The TypeRegistry now uses an attribute (`JilwerType`) instead of the
scriptable object (`TypeRegistryAsset`). This should make development a bit
easier and is a better general pattern Jilwer will now follow for future systems.
- Jilwer will use its custom Error enum for its API, and the general pattern
can be used for your own stuff using the Jilwer Error enum.

### Added

- Jilwer Type Attribute
- Help buttons (Gravinium/Jilwer/Help/*)
- Error enum

### Changed

- Swapped asmdef from old `org.gravinium.jilwer` to new `Gravinium.Jilwer`.
- Changed UdonSharp asmdef to match above change.
- Renamed ObjectArrayList to ArrayList
- Changed everything to use the new Error pattern.
- Type Registry now stores information in a dictionary.
- Type Registry objects now start disabled.

### Removed

- Type Registry Asset

## [0.1.0](https://github.com/Gravinium-VR/Jilwer/releases/tag/0.1.0) - 2026-04-27

### Added
- Type Registry
- Init version
