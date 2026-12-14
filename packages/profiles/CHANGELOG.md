# @talisman-midi/profiles

## 0.0.7

### Patch Changes

- 3e0efbf: Adjust Note-Off behavior for Launchpad Pro mk2/3

  The Launchpad Pro MK2 sends a Node On with velocity 0 to indicate a performance
  pad being released, this update ensures that these MIDI messages are now
  correctly interpreted as "release" events.

- b88d299: Address testing feedback for LP Pro Mk2
- 2d5aa7a: Remove unnecessary dependency
- Updated dependencies [2d5aa7a]
  - @talisman-midi/talisman@0.1.4

## 0.0.6

### Patch Changes

- 099cd26: Improve the interface / constants exported from talisman profiles for easier use
- 099cd26: [breaking] Correct typo in APC MINI profile ID
- 099cd26: [breaking] change name properties for inputs / outputs

  To simplify usage with MIDI libraries that expose inputs & outputs as an object
  with a `name` string property (such as `@arcanewizards/midi`),
  introduce some generics, and simplify the property name to match.

- Updated dependencies [099cd26]
  - @talisman-midi/talisman@0.1.3

## 0.0.5

### Patch Changes

- 201344b: Adjust bitchboy profile

  Make the first row of keys nature: grid,
  so apps that require a minimum grid of 5 rows can use this area.

- 17ed721: Update README
- Updated dependencies [17ed721]
  - @talisman-midi/talisman@0.1.2

## 0.0.4

### Patch Changes

- 1d36ecd: Bump version to publish to new namespace from CI

  All packages and apps have now been moved into the
  [@talisman-midi](https://www.npmjs.com/org/talisman-midi) namespace on NPM.
  This version bump is to make the first publish to this namespace from CI.

- Updated dependencies [1d36ecd]
  - @talisman-midi/talisman@0.1.1

## 0.0.3

### Patch Changes

- 37981da: Add Mode switching to all other Novation Launchpad profiles

  All devices novation launchpad profiles (other than the MK2 MINI)
  now periodically check the current mode the device is in,
  and notify consumers that a mode switch is required when they are not in the
  correct more, or are not responding to enquiry requests.

- 9217fe3: Add testing information to profile
- Updated dependencies [10aff01]
- Updated dependencies [9217fe3]
  - @talisman-midi/talisman@0.1.0

## 0.0.2

### Patch Changes

- 658542c: Initial version bump to test publish workflow
- Updated dependencies [658542c]
  - @talisman-midi/talisman@0.0.2
