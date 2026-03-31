# Timelock-Wallet
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Timelock {
    address public owner;
    uint256 public unlockTime;

    constructor(uint256 _unlockTime) {
        owner = msg.sender;
        unlockTime = block.timestamp + _unlockTime;
    }

    function deposit() public payable {}

    function withdraw() public {
        require(msg.sender == owner, "Not owner");
        require(block.timestamp >= unlockTime, "Still locked");
        payable(owner).transfer(address(this).balance);
    }
}
