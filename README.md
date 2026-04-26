# MinNumber.sol
MinNumber.sol
pragma solidity ^0.8.20;
contract MinNumber {
    function min(uint a, uint b) public pure returns(uint) {
        return a < b ? a : b;
    }
}
