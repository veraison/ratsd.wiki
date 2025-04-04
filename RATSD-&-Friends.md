```mermaid
block-beta
    columns 3
    Vs["Verifier(s)"]
    space
    V["CA Verifier"]
    space:3
    RATSC["RATS Agent"]
    space
    CA
    space:3
    block:ratsd:3
        columns 3
        api["REST API"]
        space
        acsr["aCSR Agent"]
        lead["Lead Attester"]:2
    end
    block:sub:2
        columns 2
        A1["SubAttester 1"]
        An["SubAttester n"]
        
    end

    acsr --> CA
    CA --> V
    RATSC --> api
    RATSC --> Vs
    lead --> A1
    lead --> An
    acsr-- "skey" -->lead
```