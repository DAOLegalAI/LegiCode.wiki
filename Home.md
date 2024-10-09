# Create the agreement
peer chaincode invoke -n mycc -C mychannel -c '{"Args":["CreateAgreement"]}'

# Check agreement status (should be called periodically or triggered by an event)
peer chaincode invoke -n mycc -C mychannel -c '{"Args":["CheckAgreementStatus"]}'

# Oracle listens for OracleRequest events and processes them
# Then the oracle submits the response
peer chaincode invoke -n mycc -C mychannel -c '{"Args":["HandleOracleResponse", "{\"isCompliant\":true,\"nonCompliantArticles\":[]}"]}'

