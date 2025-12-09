# civxn
Convergent Incentive Valued Exchange Network

# Incentives

# Initialization

## Generating a synchronous connection

To keep communication efficient, we want to minimize network communication, and use internal states to our advantage. 
First two node (nd1, nd2) have to agree on a *sync token* that will enable synchronous transmission of encrypted data.

```
                      nd1                                  nd2                        
                                                                                      
                       │start                               │start                    
                       │detect crypto libs (.so)            │detect crypto libs (.so) 
             pub1,pri1 │create pki                          │create pki               
                 conn1 │create conn tok (conn1)             │create conn tok (conn2)  
                       │                                    │                         
                       │                                    │                         
            send  pub1 │◄──────────────────────────────────►│ send  pub2              
            recv  pub2 │          broadcast async           │ recv pub1               
                       │                                    │                         
                       │                                    │                         
      send pub2(conn1) │◄──────────────────────────────────►│ pub1(conn2) send        
      recv pub1(conn2) │               accept               │ recv pub2(conn1)        
      pri1(pub1(conn2) │                                    │ pri2(pub2(conn1)        
                       │                                    │                         
         conn1 + conn2 │                                    │ conn1 + conn2           
            = sync3    │                                    │   = sync3               
                       │                                    │                         
    send pub2(sync3)   │                                    │  pub1(sync3) send       
    recv pub1(sync3)   │                                    │  recv pub1(sync3        
    pri1(pub1(sync3)   │                                    │  pri2(pub2(sync3))      
         = senc3       │                                    │      = senc3            
                       │                                    │                         
          compare      │                                    │     compare             
        sync3=senc3    │                                    │   sync3=senc3           
                       │        synchronous connect         │                         
                       │                                    │
```

This is done by both applications: 
1. generating a pki pair
2. sharing their public keys with each other
3. sharing connection tokens with each other by encrypting with the other's public and decrypting with their private,
4. then producing a new sync token used for encrypting message. This sync token should never leave the server (similar to a private key)
5. Encrypted messages can now be securely sent, basically the above process is just SSL

Now peer-to-peer nodes trust each other to communicate. They must trust each other in terms of common state.

## Synchronous State

The nodes can all be adversarial, meaning they attempt to impose a private state upon other nodes.
This is an unavoidable occurance, so many solutions, like blockchains, attempt to utilize consensus protocols.
The highest standard of security in decentralized networks is asynchronous Byzantine Fault Tolerance (aBFT).

The first basic state of a network, is the "trusted" nodes of the network. 
Nodes must trust one another and deincentivize adversarial states or actions.
Thus we eliminate leader nodes

Democratized State vs. Pooled State

In terms of voting, either every individual nodes vote matters, or nodes select "representatives" that vote on their behalf. 
A democratized state may have a slower consensus (requires more participants) but is more representative of the individual, while a pooled state is faster, more representative of the populace, but subject to gerrymandering (if bad actors present)

Permuted State vs. Combinatorial State

Depending on the network, it can prefer transactions to be permuted (ordered or timesamped) or combinatorial (just the same transactions, order does not matter)

Timeless State vs. Ephemeral State

Depending on the network, nodes must agree on how long it wants to keep transactions. This differs from a blockchain where the entire history since genesis is tracked.

Private State vs. Public State

Depending on the network, nodes must agree on what state remain private (unique to a node that does not need consensus or syncrhonization) and public state (consensus based synchronous information)



