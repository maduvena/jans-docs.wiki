Designing an AI bot that uses OpenSearch for data retrieval and Janssen's Cedarling to define permissions for actions.
```
title Dovie AI 


participant User
participant BOT (Dovie.ai)
participant AS
participant RP support.gluu.org
participant Opensearch
participant NLP Deepseek

autonumber 1

User -> AS: register
BOT (Dovie.ai) -> AS : register 
User -> BOT (Dovie.ai) : recieves query, say L1 support ticket
BOT (Dovie.ai) -> RP support.gluu.org : inspect policy, do I have permission to answer an L1 support ticket?
RP support.gluu.org -> RP support.gluu.org : check the cedar policy
RP support.gluu.org -> Opensearch : send query
Opensearch -> Opensearch : Authorize data and create a decision log
Opensearch -> NLP Deepseek : search query
NLP Deepseek ->Opensearch: return result
Opensearch-> RP support.gluu.org : recieve result 
RP support.gluu.org -> BOT (Dovie.ai) : return result  
BOT (Dovie.ai) -> User: result
```

### 1. Support portal - envt creation in progress ( Zico / Ganesh)
### 2. Jans VM - ready - madhu
### 3. Deepseek - Opensearch connector + BOT
https://opensearch.org/blog/OpenSearch-Now-Supports-DeepSeek-Chat-Models/


### Playground envt
1. Opensearch - https://playground.opensearch.org/app/home#/