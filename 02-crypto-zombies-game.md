# 🧟 CryptoZombies — Lesson 1: Making the Zombie Factory

**Progress:** `███████████████` 15/15 (Lesson 1 completed)

```solidity
// Specifies the Solidity compiler version range (0.5.0 up to, not including, 0.6.0)
pragma solidity >=0.5.0 <0.6.0;

// Main contract that stores zombie data and handles creating new zombies
contract ZombieFactory {

    // Notifies external apps/frontends whenever a new zombie is stored
    event NewZombie(uint zombieId, string name, uint dna);

    // Number of digits that make up a zombie's DNA
    uint dnaDigits = 16;

    // 10^16, used later with the modulo operator (%) to keep DNA strictly 16 digits long
    uint dnaModulus = 10 ** dnaDigits;

    // Custom data type grouping a zombie's attributes together
    struct Zombie {
        string name;
        uint dna;
    }

    // Dynamic array stored on-chain; `public` auto-generates a getter function to read entries
    Zombie[] public zombies;

    // Internal helper that appends a new Zombie to storage and emits its index as ID
    function _createZombie(string memory _name, uint _dna) private {
        uint id = zombies.push(Zombie(_name, _dna)) - 1;
        emit NewZombie(id, _name, _dna);
    }

    // Read-only helper (`view`) that hashes `_str` and trims the result to 16 digits
    function _generateRandomDna(string memory _str) private view returns (uint) {
        uint rand = uint(keccak256(abi.encodePacked(_str)));
        return rand % dnaModulus;
    }

    // Public entry point that derives DNA from `_name` and delegates storage to `_createZombie`
    function createRandomZombie(string memory _name) public {
        uint randDna = _generateRandomDna(_name);
        _createZombie(_name, randDna);
    }
}
```
# 🧟 CryptoZombies — Lesson 2: Zombies Attack Their Victims

**Progress:** `███████░░░░░░░░` 7/15

## `zombiefactory.sol`

```solidity
// Specifies the Solidity compiler version range (0.5.0 up to, not including, 0.6.0)
pragma solidity >=0.5.0 <0.6.0;

// Base contract managing zombie creation, DNA generation, and ownership records
contract ZombieFactory {

    // Notifies external apps/frontends whenever a new zombie is stored
    event NewZombie(uint zombieId, string name, uint dna);

    // Number of digits that make up a zombie's DNA
    uint dnaDigits = 16;

    // 10^16, used with the modulo operator (%) to keep DNA strictly 16 digits long
    uint dnaModulus = 10 ** dnaDigits;

    // Custom data type grouping a zombie's attributes together
    struct Zombie {
        string name;
        uint dna;
    }

    // Dynamic array stored on-chain; `public` auto-generates a getter function
    Zombie[] public zombies;

    // Maps each zombie ID to its owner's address
    mapping (uint => address) public zombieToOwner;

    // Tracks how many zombies each address owns
    mapping (address => uint) ownerZombieCount;

    // Internal helper that stores a new zombie, assigns ownership to `msg.sender`, and emits `NewZombie`
    function _createZombie(string memory _name, uint _dna) private {
        uint id = zombies.push(Zombie(_name, _dna)) - 1;
        zombieToOwner[id] = msg.sender;
        ownerZombieCount[msg.sender]++;
        emit NewZombie(id, _name, _dna);
    }

    // Read-only helper (`view`) that hashes `_str` and trims the result to 16 digits
    function _generateRandomDna(string memory _str) private view returns (uint) {
        uint rand = uint(keccak256(abi.encodePacked(_str)));
        return rand % dnaModulus;
    }

    // Public entry point restricted to callers who do not own a zombie yet
    function createRandomZombie(string memory _name) public {
        require(ownerZombieCount[msg.sender] == 0);
        uint randDna = _generateRandomDna(_name);
        _createZombie(_name, randDna);
    }

}
```

## `zombiefeeding.sol`

```solidity
// Specifies the Solidity compiler version range (0.5.0 up to, not including, 0.6.0)
pragma solidity >=0.5.0 <0.6.0;

// Imports `ZombieFactory` so it can be inherited below
import "./zombiefactory.sol";

// Child contract inheriting state variables, mappings, and accessible functions from `ZombieFactory`
contract ZombieFeeding is ZombieFactory {

    // Verifies ownership of `_zombieId` and opens a `storage` pointer to that zombie
    function feedAndMultiply(uint _zombieId, uint _targetDna) public {
        require(msg.sender == zombieToOwner[_zombieId]);
        Zombie storage myZombie = zombies[_zombieId];
        // start here
    }

}
```
markdown
---

# 🧟 CryptoZombies — Lesson 2: Zombies Attack Their Victims

**Progress:** `███████████████` 15/15 (Lesson 2 completed)

**Achievements:** Upgraded `Alan` to Level 2 and added `NoName` (a CatZombie) to the army.

## What I Built & Covered

- **Ownership & state tracking:** Mapped zombie IDs to owner addresses (`zombieToOwner`) and tracked per-address counts (`ownerZombieCount`) using `msg.sender`.

- **Input & access checks:** Used `require` to restrict initial zombie creation and verify ownership (`msg.sender == zombieToOwner[_zombieId]`) before feeding.

- **Storage pointers & inheritance:** Split logic across `zombiefactory.sol` and `zombiefeeding.sol`, switched `_createZombie` from `private` to `internal` so child contracts can call it, and accessed on-chain structs via `storage` references.

- **External contract calls:** Declared `KittyInterface`, cast the external address into the interface type, called `getKitty(_kittyId)`, and unpacked only the 10th return value (`genes`) using tuple destructuring `(,,,,,,,,,kittyDna)`.

- **Species-specific DNA rule:** Updated `feedAndMultiply` so feeding on kitties sets the last two DNA digits to `99` (producing a CatZombie).

## Smart Contract Auditing Notes

- **The industry has matured:** Strong engineering teams routinely apply baseline defenses — role modifiers (`onlyOwner`, `onlyAdmin`), `ReentrancyGuard`, proper visibility (`internal` / `private`), and standard virtual-share or dust checks.

- **Surface-level bugs are no longer where most exploits live:** Textbook issues like missing modifiers, naive spot-price oracle reads, basic cross-chain message desyncs, or simple single-call rounding errors are widely known and usually caught before deployment.

- **Exploits still happen because bugs moved deeper:** Real vulnerabilities hide in multi-step state transitions, protocol composition across otherwise audited contracts, subtle business-logic assumptions, and updates that break older invariants.

- **Takeaway for my workflow:** Reading code down to every type, scope, and state change matters more than skimming with checklists. Stateless fuzzing across isolated calls misses deep bugs; real value comes from building strong pattern recognition through audit reports and writing custom **stateful invariants** that test sequences of actions.
Используйте код с осторожностью.
