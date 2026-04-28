# Simple-ERC721-NFT-with-Mint-Control
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract BaseNFTCollection {
    string public name = "Base Deep NFT";
    string public symbol = "BDNFT";

    mapping(uint256 => address) public ownerOf;
    mapping(address => uint256) public balanceOf;
    mapping(uint256 => string) public tokenURI;

    uint256 public totalSupply;
    address public owner;

    error NotOwner();
    error TokenExists();

    event Transfer(address indexed from, address indexed to, uint256 indexed tokenId);
    event Minted(address indexed to, uint256 tokenId);

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        if (msg.sender != owner) revert NotOwner();
        _;
    }

    function mint(address to, uint256 tokenId, string memory uri) public onlyOwner {
        if (ownerOf[tokenId] != address(0)) revert TokenExists();

        ownerOf[tokenId] = to;
        balanceOf[to] += 1;
        tokenURI[tokenId] = uri;
        totalSupply++;

        emit Transfer(address(0), to, tokenId);
        emit Minted(to, tokenId);
    }
}
