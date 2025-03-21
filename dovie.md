Designing an AI bot that uses OpenSearch for data retrieval and Janssen's Cedarling to define permissions for actions can be a powerful tool to manage both the access control and learning capabilities of the bot. 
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
Overview
This design document describes the updated sequence of interactions between the components of the Dovie AI system based on the latest sequence diagram. The updated flow still involves the user submitting queries, but with a more refined process, especially in terms of authorization, policy inspection, and interaction with Opensearch and NLP Deepseek for processing the query.

Participants
User: Initiates the query, seeking information or a response (e.g., L1 support ticket).
BOT (Dovie.ai): The AI system responsible for processing the query from the user and interacting with external services to get results.
AS (Authorization Service): Responsible for handling user and bot registration and ensuring appropriate permissions.
RP support.gluu.org: The service that checks and enforces the policy regarding whether the bot can respond to a specific type of query.
Opensearch: The search service that retrieves authorized data based on the query and processes it.
NLP Deepseek: A natural language processing (NLP) service that interprets the query and returns the most relevant results.
Updated Flow Description
User Registers with AS:

The User initiates a registration process with the Authorization Service (AS). This is essential for identifying the user within the system and ensuring access rights.
BOT (Dovie.ai) Registers with AS:

The BOT (Dovie.ai) also sends a registration request to the AS to ensure it is authorized to communicate with the user and query other system services.
User Submits Query to BOT (Dovie.ai):

The User submits a query to BOT (Dovie.ai), such as a request to resolve an L1 support ticket. The bot receives the query and starts processing it.
BOT (Dovie.ai) Requests Permission from RP support.gluu.org:

The BOT (Dovie.ai) sends a request to RP support.gluu.org to inspect the policy and check whether it has permission to answer an L1 support ticket.
This step ensures that the bot is authorized to process such requests by verifying against the policies stored in RP support.gluu.org.
RP support.gluu.org Checks Cedar Policy:

RP support.gluu.org checks the Cedar policy to see if the BOT (Dovie.ai) is allowed to respond to the L1 support ticket query.
This step is important for enforcing security and compliance in the system.
RP support.gluu.org Sends Query to Opensearch:

After confirming that the bot has the necessary permissions, RP support.gluu.org sends a query to Opensearch to retrieve relevant data associated with the L1 support ticket.
Opensearch Authorizes Data and Logs the Decision:

Opensearch processes the query by ensuring the data can be retrieved, authorized, and appropriately logged in a decision log. This step ensures that all data access is tracked for accountability and auditing purposes.
Opensearch Sends Query to NLP Deepseek:

After authorizing the query, Opensearch forwards the search query to NLP Deepseek for natural language processing. NLP Deepseek uses AI to understand the context of the query and retrieve relevant results.
NLP Deepseek Returns Results to Opensearch:

NLP Deepseek processes the query and returns the results (such as answers, documents, or relevant data) to Opensearch.
Opensearch Sends Results to RP support.gluu.org:

Opensearch forwards the processed results to RP support.gluu.org, where they can be validated or further processed before being sent back to the BOT (Dovie.ai).
RP support.gluu.org Sends Results to BOT (Dovie.ai):

RP support.gluu.org returns the results to BOT (Dovie.ai) after performing any necessary validations or adjustments. This ensures that the bot has the accurate, authorized, and processed results.
BOT (Dovie.ai) Sends Result to User:

Finally, BOT (Dovie.ai) sends the results back to the User, completing the query processing and providing the necessary information regarding the L1 support ticket.
Updated Interaction Flow with Detailed Steps
1. User -> AS: Register
The User initiates the registration process by submitting a request to Authorization Service (AS) with their credentials, allowing them to be authenticated and authorized.
2. BOT (Dovie.ai) -> AS: Register
The BOT (Dovie.ai) sends a similar registration request to AS to establish its identity and get authorization for interacting with the user and querying external systems.
3. User -> BOT (Dovie.ai): Receive Query (L1 Support Ticket)
The User sends a query (e.g., an L1 support ticket) to BOT (Dovie.ai) for processing. This query could be related to any technical or support issue.
4. BOT (Dovie.ai) -> RP support.gluu.org: Inspect Policy
BOT (Dovie.ai) contacts RP support.gluu.org to inspect the policy and determine if it has permission to handle the L1 support ticket query.
This step ensures that the bot's actions are authorized by the policy system.
5. RP support.gluu.org -> RP support.gluu.org: Check Cedar Policy
RP support.gluu.org checks the Cedar policy, which could include conditions and rules that govern what the bot can and cannot do, depending on the type of query.
6. RP support.gluu.org -> Opensearch: Send Query
Once the BOT (Dovie.ai) is authorized, RP support.gluu.org sends a query to Opensearch to retrieve relevant data or support information for the query.
7. Opensearch -> Opensearch: Authorize Data and Create Decision Log
Opensearch first checks whether the data can be accessed and authorized under the given query. It also logs the decision in a decision log, ensuring that all interactions are auditable.
8. Opensearch -> NLP Deepseek: Search Query
Opensearch sends the query to NLP Deepseek, where natural language processing is applied to interpret the query, search for relevant information, and retrieve possible answers.
9. NLP Deepseek -> Opensearch: Return Result
NLP Deepseek returns the processed results (such as text, answers, or relevant documents) to Opensearch, which ensures the results are ready for forwarding to the next step.
10. Opensearch -> RP support.gluu.org: Receive Result
Opensearch sends the processed query results back to RP support.gluu.org for final validation, processing, or further adjustments based on system policies.
11. RP support.gluu.org -> BOT (Dovie.ai): Return Result
RP support.gluu.org sends the validated results to BOT (Dovie.ai) for presenting to the user. This ensures that the bot has access to authorized, relevant, and validated results.
12. BOT (Dovie.ai) -> User: Return Result
BOT (Dovie.ai) sends the results back to the User, completing the process. The user receives the relevant information or support for their L1 support ticket.
Conclusion
The updated sequence diagram introduces a refined process with more detailed interactions, especially in the areas of policy inspection, authorization, and decision logging. The flow ensures that the user's query is processed securely and efficiently, with relevant data being retrieved from Opensearch and interpreted by NLP Deepseek. The final result is returned to the user after passing through various layers of policy checks and processing.