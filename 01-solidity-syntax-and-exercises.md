# 01. Solidity Basics: Types, Functions, Access Modifiers & Practice Exercises

Working log covering core Solidity syntax (`^0.8.0`), state and memory handling, inheritance, modifiers, events, hashing, and ETH transfers. Vulnerability deep-dives live in a separate security repository.

---

## 1. Value Types, Arrays, Structs & Mappings

* `uint` (`uint256`): unsigned (non-negative) integer (`>= 0`); smaller widths like `uint8` span `0..255`.
* `string`: UTF-8 text.
* `bool`: `true` or `false` (default value: `false`).
* `address`: 20-byte account or contract address.
* `struct`: custom grouped record.
* Dynamic array (`T[]`): zero-indexed ordered list; `.push(value)` appends to the end.
* `mapping(KeyType => ValueType)`: key-value lookup table; querying an unset key returns the value type's default value.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract BasicsPractice {
    uint public myAge = 22;
    string public myName = "Adriana";
    bool public isWhiteHat = true;

    uint[] public studentIds;
    string[] public studentNames;

    mapping(uint => bool) public examRegistry;
    mapping(address => string) public studentFaculties;
    mapping(string => string) public listOfNames;
    mapping(address => bool) public hasAccess;

    struct Student {
        string name;
        uint studentId;
        address wallet;
        bool examPassed;
    }

    function seedExamples() public {
        studentIds.push(1523459);
        studentNames.push("Adriana");
        examRegistry[1524562] = true;
        studentFaculties[0x71C0000000000000000000000000000000000000] = "chemistry faculty";
        listOfNames["Adriana"] = "Valency";
        hasAccess[0xAAA0000000000000000000000000000000000000] = true;
    }
}
```

### Zombie & Ghost Warm-Up Values

```solidity
string public cryptoName = "Solidity";
uint public myZombieCount = 5;
bool public isWhiteHacker = true;
string[] public zombieNames;
mapping(uint => address) public zombieOwner;

uint public ghostId = 999;
string public ghostName = "Ghost";
```

---

## 2. Data Locations, Functions & Visibility

* `storage`: persistent contract state.
* `memory`: temporary mutable buffer for function execution (required on reference parameters like `string`).
* `calldata`: read-only external input location, cheaper in gas for external calls.
* `view`: reads contract state without modifying it.
* `pure`: neither reads nor modifies contract state.
* Visibility levels: `public` (internal and external), `external` (external calls only; cannot be combined with `public`), `internal` (current and derived contracts), `private` (current contract only, not child contracts).
* `returns (T)` declares the return type in the signature; `return value;` exits the function and hands back the result.

```solidity
function registerMarriage(string memory _husband, string memory _wife) public {}
function createZombie(string memory _name, uint _dna) public {}
function setFaculty(string memory _name) public {}
function updateWallet(address _wallet) public {}

function multiplyNumbers(uint _a, uint _b) public pure returns (uint) {
    return _a * _b;
}

function calculateTax(uint _amount) public pure returns (uint) {
    return _amount / 10;
}

function addFive(uint _number) public pure returns (uint) {
    return _number + 5;
}
```

---

## 3. Inheritance & Interfaces

To inherit with `is` across separate files, the parent file must first be imported with `import`. Interfaces declare external function signatures without bodies.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "./ZombieFactory.sol";

contract ZombieFeeding is ZombieFactory {}

interface KittyInterface {
    function getKitty(uint _id) external view returns (string memory name, uint dna);
}
```

```solidity
import "./MsuBase.sol";

contract LawRegistry is MsuBase {}
```

---

## 4. Constructors, Modifiers, Events & Time Checks

* `constructor()`: runs once at deployment.
* `modifier`: wraps function execution; `_;` marks where the function body runs.
* `event` + `emit`: writes structured logs to transaction receipts.
* `require(condition, "reason")`: reverts execution with a message when `condition` is false.
* Time units: `1 days` equals `86400` seconds; comparisons use `block.timestamp`, and block-based cutoffs use `block.number`.
* Identifiers are case-sensitive (`lawyer` and `Lawyer` are distinct names).

```solidity
contract University {
    address public lawyer;
    uint public contractDeadline;
    uint public cooldownTime = 1 days;

    event CaseArchived(uint caseId);
    event NewZombie(uint zombieId, string name);
    event MoneyWithdrawn(address user, uint amount);

    constructor() {
        lawyer = msg.sender;
    }

    modifier onlyLawyer() {
        require(msg.sender == lawyer, "Not the lawyer");
        _;
    }

    function archiveCase(uint _caseId) public onlyLawyer {
        emit CaseArchived(_caseId);
    }

    function passIt() public view {
        require(block.timestamp < contractDeadline, "Deadline passed!");
    }
}
```

---

## 5. Type Casting & Built-In Checked Arithmetic

Solidity `0.8.x` reverts on integer overflow and underflow by default. Mixing widths such as `uint8` and `uint256` requires explicit casting:

```solidity
uint8 public smallNumber = 2;
uint256 public bigNumber = 100;
uint256 public result = bigNumber + uint256(smallNumber);
```

---

## 6. Hashing (`keccak256`)

Solidity's built-in `keccak256(bytes)` returns a 32-byte digest (`bytes32`) implementing the Keccak-256 hash function.

```solidity
bytes32 public lawHash = keccak256(abi.encodePacked("Law"));

function verifyKeyword(string memory _word) public pure returns (bool) {
    return keccak256(abi.encodePacked(_word)) == keccak256(abi.encodePacked("MsuLaw"));
}
```

---

## 7. Receiving & Sending ETH

Functions accepting ETH are marked `payable` and read the attached wei amount via `msg.value`. Contract balance is read via `address(this).balance`. Solidity provides three low-level/member ways to send ETH: `.transfer(amount)`, `.send(amount)`, and `.call{value: amount}("")`.

```solidity
contract MsuBank {
    address public owner;
    mapping(address => uint) public balances;

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not an owner!");
        _;
    }

    function deposit() public payable {
        require(msg.value > 0, "You need to send some ETH!");
        balances[msg.sender] += msg.value;
    }

    function withdrawAll() public onlyOwner {
        uint contractBalance = address(this).balance;
        require(contractBalance > 0, "No money in the cash register!");
        (bool success, ) = payable(owner).call{value: contractBalance}("");
        require(success, "Transfer failed");
    }
}
```

Warm-up payable exercises:

```solidity
function buyZombie(string memory _name) public payable {
    require(msg.value >= 1 ether, "Not enough money");
}

contract Richman {
    address public lawyer;

    constructor() {
        lawyer = msg.sender;
    }

    function paySalary() public {
        payable(lawyer).transfer(5 ether);
    }
}
```
# 📘 Solidity Cheat Sheet: `struct`, Brackets & Punctuation

## 1. What `struct` Actually Is

A `struct` is a custom record grouping **any number of fields** (1, 2, 10+) of **different types** under one name — similar to a form or registry card with named fields.

```solidity
struct Zombie {
    string name;   // text field
    uint dna;      // unsigned integer field
    uint32 level;  // additional fields can be added as needed
    bool ready;    // boolean flag (true / false)
}
```

Instead of maintaining separate arrays for each field (which can easily go out of sync), all fields travel together as a single entry.

## 2. Brackets & Punctuation Reference

| Symbol | Role | Examples |
| :--- | :--- | :--- |
| `{ ... }` | Opens and closes a block or field list | `contract Name { ... }`, `function foo() { ... }`, `struct Zombie { ... }` |
| `( ... )` | Inputs, conditions, return types, and calls | `function foo(uint _x)`, `_createZombie(_name, randDna)`, `require(...)`, `Zombie(_name, _dna)`, `returns (uint)` |
| `[ ... ]` | Array type declaration or lookup by index/key | `Zombie[] public zombies;`, `zombies[_zombieId]`, `zombieToOwner[_zombieId]` |
| `;` | Ends a single statement or declaration | `uint dnaDigits = 16;`, `require(...);`, `emit ...;`, `return ...;`, `import "...";`, fields inside `struct` |
| `,` | Separates items inside `( ... )` | `(uint _zombieId, uint _targetDna)`, `(id, _name, _dna)` |

## 3. Common Punctuation Rules

- Inside `struct { ... }`, end every field declaration with `;` (not `,`).
- Do **not** put `;` after the closing `}` of `contract`, `function`, or `struct`.
- Inside `( ... )`, separate arguments with `,` and omit any trailing comma after the last item.
- Use `=` to assign a value (`uint id = ...;`) and `==` to compare values (`require(msg.sender == zombieToOwner[_zombieId]);`).
