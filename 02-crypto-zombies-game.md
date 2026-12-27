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
