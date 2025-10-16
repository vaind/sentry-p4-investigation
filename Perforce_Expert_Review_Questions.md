# Perforce Integration - Expert Review Questions

## Priority Questions for Perforce Team

### 1. API Capabilities & Limitations

**Authentication & Access Control**
- For ticket-based auth (12-hour TTL default), what's the best practice for automatic renewal?
- When using SSL (P4PORT=ssl:host:port), how should we manage P4TRUST fingerprints at scale?
- At security level 4+, where tickets are mandatory, can service accounts use non-expiring tickets?
- How do we respect P4 protections when fetching code for stack trace linking?
- Is there a way to check user permissions before attempting operations?

**Performance & Scale**
- What are the rate limits for P4 API calls?
- How should we handle large depots (>1TB, millions of files)?
- Is there a way to get incremental updates instead of full depot queries?
- What's the most efficient way to traverse depot file trees?

**API Coverage**
- Is there an equivalent to GitHub's tree API for getting repository structure?
- Can we get file content at specific changelists efficiently?
- Is there a webhook/trigger mechanism for real-time changelist notifications?
- How can we detect file moves/renames across changelists?

### 2. Technical Implementation

**Depot Structure**
- How should we handle classic depots vs streams?
- What's the best way to map workspace mappings to actual depot paths?
- How do we handle view specifications and exclusions?
- Should we support graph depots (Git repos in P4)?

**Change Tracking**
- What's the most efficient way to get changelists between two points?
- How do we handle integrated (merged) changes?
- Can we track changes across branches/streams efficiently?
- How to identify "suspect" changelists (similar to Git blame)?

**File Operations**
- Best practice for fetching file content without syncing entire workspace?
- How to handle large binary files that shouldn't be fetched?
- Can we get file metadata without content (size, type, etc.)?
- How to implement efficient file search across depots?

### 3. Integration Patterns

**Swarm Integration**
- Should Swarm be required or optional for code review features?
- Can we use Swarm REST API alongside P4 API?
- How to handle installations without Swarm?
- What features are Swarm-exclusive vs native P4?

**Triggers & Automation**
- Can we use P4 triggers for push-based updates?
- What's the impact of triggers on server performance?
- How to handle trigger failures gracefully?
- Can triggers work with P4 proxies/replicas?

### 4. Edge Cases & Special Scenarios

**Multi-Site Deployments**
- How to handle P4 proxies and edge servers?
- Should we connect to commit servers or edge servers?
- How does this affect changelist visibility?
- Impact on API performance?

**Large Files & Binary Assets**
- How to identify and skip binary files efficiently?
- Can we get text file detection from P4 metadata?
- Best practice for game assets (art, audio, etc.)?
- Memory/bandwidth considerations?

**Security & Compliance**
- How to handle P4 protections and permissions?
- Can we respect IP restrictions?
- Audit logging requirements?
- Encrypted connections support?

### 5. Feature Feasibility

Please indicate feasibility (Easy/Medium/Hard/Impossible) for each:

| Feature | Description | Feasibility? |
|---------|-------------|--------------|
| Stack trace linking | Link errors to source files in P4 | ? |
| Suspect changelists | Identify changes that likely caused issues | ? |
| File blame | Get last change per line of code | ? |
| Code ownership | Map files to responsible developers | ? |
| Auto-discovery | Find code paths from stack traces | ? |
| Changelist webhooks | Real-time notifications of submissions | ? |
| PR/Review comments | Comment on Swarm reviews | ? |
| Create changelists | Programmatically create changes (for AI fixes) | ? |
| File search | Search for files by name/pattern | ? |
| Release tracking | Track changelists in releases | ? |

### 6. Customer Environment Assumptions

Based on game developer feedback, please validate:
- Most customers self-host P4 servers (true?)
- Typical depot size is 100GB-10TB (accurate?)
- Mixed text/binary content is common (correct?)
- Swarm adoption is <50% (estimate?)
- P4V is primary client (vs command line?)
- Stream-based workflows are becoming standard (trend?)

### 7. Recommended Architecture

**Connection Strategy**
- P4Python requires `disable_tmp_cleanup()` for parallel connections - are there other gotchas?
- P4Java's IOptionsServer is "partially thread-safe" - what exactly should we avoid?
- Should we use one connection per thread or implement a connection pool?
- What's the overhead of connect/disconnect vs keeping connections alive?
- How to handle connection failures/timeouts gracefully?

**Caching Strategy**
- What data is safe to cache (depot structure, file metadata)?
- Recommended cache TTLs?
- How to detect cache invalidation events?

**Scaling Approach**
- Should we use P4 replicas for read operations?
- How to distribute load across P4 infrastructure?
- Batch operation recommendations?

### 8. Alternative Approaches

If standard P4 APIs are insufficient:
- Could P4 broker help with caching/routing?
- Should we consider P4API.NET or P4Python?
- Would a P4 extension/plugin be better?
- Could we leverage P4 journals for change tracking?

### 9. Future Considerations

- Helix Core evolution - any upcoming API changes?
- GraphQL or REST API roadmap?
- Helix4Git implications?
- Cloud vs on-premise feature parity?

### 10. Success Metrics

What would Perforce consider success metrics for this integration?
- Number of API calls per operation?
- Acceptable response times?
- Error rate thresholds?
- Resource consumption targets?

## Next Steps

1. **Technical Spike** - We'd like to prototype:
   - Basic authentication flow
   - Fetching recent changelists
   - Getting file content for stack trace linking
   - Simple blame operation

2. **API Access** - What do we need for:
   - Development/test server access?
   - API documentation access?
   - Support channel for questions?
   - Partner/integration program?

3. **Validation** - Can Perforce team:
   - Review our implementation plan?
   - Provide reference implementations?
   - Connect us with existing integrators?
   - Suggest optimization strategies?

## Contact Information

Please provide:
- Technical contact for API questions
- Business contact for partnership discussion
- Support channel for development phase
- Documentation resources beyond public docs

---

**Note**: This document is based on our understanding of Perforce from public documentation and may contain incorrect assumptions. Your expertise is crucial for validating our approach and ensuring a successful integration that serves the game development community well.