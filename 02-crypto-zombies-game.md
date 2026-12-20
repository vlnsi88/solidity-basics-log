## 🧟 CryptoZombies — Lesson 1: Making the Zombie Factory

**Progress:** `███████░░░░░░░░` **7 / 15** (Chapters 1–7 completed)

```solidity
// Specifies the Solidity compiler version range (0.5.0 up to, not including, 0.6.0)
pragma solidity >=0.5.0 <0.6.0;

// Main contract that stores zombie data and handles creating new zombies
contract ZombieFactory {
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

    // Public function to create a zombie; `memory` holds `_name` temporarily during execution,
    // while `uint` is a value type and is passed by value automatically
    function createZombie(string memory _name, uint _dna) public {
        // start here
    }
}
```

