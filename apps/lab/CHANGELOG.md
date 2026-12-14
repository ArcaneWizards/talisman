# @talisman-midi/lab

## 0.1.5

### Patch Changes

- 3e0efbf: Adjust Note-Off behavior for Launchpad Pro mk2/3

  The Launchpad Pro MK2 sends a Node On with velocity 0 to indicate a performance
  pad being released, this update ensures that these MIDI messages are now
  correctly interpreted as "release" events.

- b88d299: Address testing feedback for LP Pro Mk2
- Updated dependencies [3e0efbf]
- Updated dependencies [b88d299]
- Updated dependencies [2d5aa7a]
  - @talisman-midi/profiles@0.0.7
  - @talisman-midi/talisman@0.1.4

## 0.1.4

### Patch Changes

- Updated dependencies [099cd26]
- Updated dependencies [099cd26]
- Updated dependencies [099cd26]
  - @talisman-midi/profiles@0.0.6
  - @talisman-midi/talisman@0.1.3

## 0.1.3

### Patch Changes

- 17ed721: Update README
- Updated dependencies [201344b]
- Updated dependencies [17ed721]
  - @talisman-midi/profiles@0.0.5
  - @talisman-midi/talisman@0.1.2

## 0.1.2

### Patch Changes

- 8006439: Improve connection lifecycle management
- 62621b4: Update logo URL in README
- Updated dependencies [8006439]
  - @talisman-midi/assets@0.1.1

## 0.1.1

### Patch Changes

- 1d36ecd: Bump version to publish to new namespace from CI

  All packages and apps have now been moved into the
  [@talisman-midi](https://www.npmjs.com/org/talisman-midi) namespace on NPM.
  This version bump is to make the first publish to this namespace from CI.

- Updated dependencies [1d36ecd]
- Updated dependencies [1d36ecd]
  - @talisman-midi/assets@0.1.0
  - @talisman-midi/profiles@0.0.4
  - @talisman-midi/talisman@0.1.1

## 0.1.0

### Minor Changes

- fcdd8be: First release ready for wide testing

### Patch Changes

- Updated dependencies [10aff01]
- Updated dependencies [9217fe3]
- Updated dependencies [37981da]
- Updated dependencies [9217fe3]
  - @talisman-midi/talisman@0.1.0
  - @talisman-midi/profiles@0.0.3

## 0.0.3

### Patch Changes

- 1272dab: Finish preparing initial release

  - Ensure that user settings are saved between launches
  - Allow users to disable logo animation
  - Display a EULA on app launch
  - Check for updates and display changes when there's an update available.

## 0.0.2

### Patch Changes

- 658542c: Initial version bump to test publish workflow
- Updated dependencies [658542c]
  - @talisman-midi/profiles@0.0.2
  - @talisman-midi/talisman@0.0.2
