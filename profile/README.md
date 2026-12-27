# It's launch week, and we brought snacks. Eight of them.

**One toolkit, released together: eight open-source checkers for AI, cloud and business software.** We could have spread them over two months, but we're bad at keeping secrets.

| The question | The tool | How we know it works |
|---|---|---|
| Why does my OData filter say "Bad Request"? | [odata-query-validator](https://github.com/Code-Ninety/odata-query-validator) | Same answer as the OASIS committee in all 1,054 official cases |
| Will Microsoft's validator like my custom connector? | [power-platform-swagger-validator](https://github.com/Code-Ninety/power-platform-swagger-validator) | Checks 138 of Microsoft's 174 rules, run over the 1,219 connectors Microsoft publishes |
| Which clients can still talk to my MCP server? | [mcp-server-version-tester](https://github.com/Code-Ninety/mcp-server-version-tester) | Compared with the official client on 82 small servers |
| Why is my AWS CLI query always empty? | [aws-cli-query-validator](https://github.com/Code-Ninety/aws-cli-query-validator) | All 908 official JMESPath cases, plus two wrong commands it found in the AWS docs |
| What does my RAG system make up without anybody noticing? | [rag-hallucination-detection-tester](https://github.com/Code-Ninety/rag-hallucination-detection-tester) | Tests your checker on RAGTruth, where people marked every made-up statement |
| Which prompt injections get past my detector? | [prompt-injection-detection-tester](https://github.com/Code-Ninety/prompt-injection-detection-tester) | 3,638 texts from four published test sets |
| Can I trust this e-invoice validator? | [e-invoice-validator-test-kit](https://github.com/Code-Ninety/e-invoice-validator-test-kit) | 1,142 official EN 16931 answers |
| What does my health record say? | [c-cda-viewer](https://github.com/Code-Ninety/c-cda-viewer) | Same words as HL7's own stylesheet in 163 official samples |

They need no account, and you can see each one's tests run on Linux, macOS and Windows.

## Here before the party

- [dynamics-365-mcp-server](https://github.com/Code-Ninety/dynamics-365-mcp-server) lets an AI assistant read Dynamics 365 Business Central, and can't write unless you allow it.
- [claude-bedrock-mcp-server](https://github.com/Code-Ninety/claude-bedrock-mcp-server) connects Claude to AWS Bedrock with a cost cap.
- [terraform-aws-eks-bedrock](https://github.com/Code-Ninety/terraform-aws-eks-bedrock) builds a private Kubernetes cluster for Bedrock.

Found a bug? Open an issue in the tool's repository. Built by [Code Ninety](https://codeninety.com).
