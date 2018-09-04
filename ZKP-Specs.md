# Zero Knowledge Proof Spec to work in





## User Story: Clientside Generator for ZK Proof


### Zk Snark

ZK Snark secret voting

1. Voting systems delegates will have binary candidates.   
2. Clientside ZK Stark generation in delegate DApp  
3. Delegate voter shall be able to enter a commit phase where they are able to register for a ticket that gives the right to vote. 
   * That ticket will have a unique ID
4. Delegate voter shall use the ticket and submit their ZK proof specifying the candidate (0 or 1) that they are voting for. 
   * After submitting the candidate the smart contract shall not reveal any data that has been entered until the reveal phase is applied. 
   * After the reveal phase is applied the smart contract shall be able to identify the winner. 
   * Delegates shall retain the option of proving that they voted for the winning candidate (or any candidate for that matter) where the ZK verifyer specifies the ticket id the delegate used to vote.


### ZK Stark BLS12-381

ZK Stark BLS12-381 implementation with similar specs as above. To demonstrate that we can use ZK Starks for more complex computations.  

This is a Rust crate for using pairing-friendly elliptic curves. Currently, only the BLS12-381 construction is implemented.   
https://github.com/zkcrypto/pairing

## User story: Anonymous Transactions on Contracts

Transactions sent that execute smart contracts on our private blockchain shows the following fields on our private chain's  blockchain explorer:  

TxHash:     
From:   
To:     
Nonce & {Position}:    
Value:  
Block Height: 6246859 (4 block confirmations)  
TimeStamp: 1 min ago (Aug-31-2018 01:41:22 PM +UTC)    

Input Data:  0x2274256400000000000000000000000000000000000000000000000000000000000000e0000000000000000000000000000000000000000000000dce8514af0f6e8a47b800000000000000000000000000000000000000000000000011790fd9163c360400000000000000000000000000000000000000000000000000000000005f5201000000000000000000000000000000000000000000000000000000000000001b624435addbb65984d64db08bff5428de4dfc6aba6754b0bc7b96af71e6f98dee2155653801cc016c9539739a668b7faf13903734955a60b8ec6a45b7e1a3358e0000000000000000000000000000000000000000000000000000000000000005000000000000000000000000edd7c94fd7b4971b916d15067bc454b9e1bad980000000000000000000000000c4a01182ab1e502a1c1d17024e4924573ce001cc0000000000000000000000001f573d6fb3f13d689ff844b4ce37794d79a7ff1c0000000000000000000000001f573d6fb3f13d689ff844b4ce37794d79a7ff1c000000000000000000000000c0829421c1d260bd3cb3e0f06cfe2d52db2ce315


User after they prove this transaction is theirs
  

> Function: quickConvertPrioritized(address[] _path, uint256 _amount, uint256 _minReturn, uint256 _block, uint8 _v, bytes32 _r, bytes32 _s)    
> MethodID: 0x22742564      

> [0]:  00000000000000000000000000000000000000000000000000000000000000e0   
> [1]:  000000000000000000000000000000000000000000000dce8514af0f6e8a47b8  
> [2]:  00000000000000000000000000000000000000000000000011790fd9163c3604  
> [3]:  00000000000000000000000000000000000000000000000000000000005f5201  
> [4]:  000000000000000000000000000000000000000000000000000000000000001b  
> [5]:  624435addbb65984d64db08bff5428de4dfc6aba6754b0bc7b96af71e6f98dee   
> [6]:  2155653801cc016c9539739a668b7faf13903734955a60b8ec6a45b7e1a3358e  
> [7]:  0000000000000000000000000000000000000000000000000000000000000005   
> [8]:  000000000000000000000000edd7c94fd7b4971b916d15067bc454b9e1bad980   
> [9]:  000000000000000000000000c4a01182ab1e502a1c1d17024e4924573ce001cc  
> [10]: 0000000000000000000000001f573d6fb3f13d689ff844b4ce37794d79a7ff1c   
> [11]: 0000000000000000000000001f573d6fb3f13d689ff844b4ce37794d79a7ff1c  
> [12]: 000000000000000000000000c0829421c1d260bd3cb3e0f06cfe2d52db2ce315   
  
