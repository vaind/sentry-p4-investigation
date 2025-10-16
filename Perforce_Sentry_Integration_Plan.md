# Perforce/Sentry Integration - Implementation Plan

**Authors**: Implementation Team
**Date**: October 2025
**Status**: Planning Phase

## Executive Summary

This document outlines a phased approach for integrating Perforce (P4) with Sentry.io, addressing the needs of game developers who use Perforce for large asset management. The plan focuses on delivering maximum value early while building toward full feature parity with GitHub integration.

## Key Considerations

### Perforce-Specific Challenges
1. **Self-hosted deployments**: Most game developers self-host Perforce servers
2. **Large binary files**: Unlike Git, Perforce is optimized for large binary assets
3. **Different terminology**: Changelists vs commits, depots vs repositories
4. **Authentication**: P4 uses different auth mechanisms than cloud-based SCMs
5. **API differences**: Perforce APIs differ significantly from Git-based systems

### Core Value Propositions
Based on analysis, the highest-value features for initial release are:
1. **Stack trace linking** - Navigate directly from errors to source code
2. **Suspect commits/changelists** - Identify which changes likely caused issues
3. **Release tracking** - See which changelists are included in each release
4. **Code ownership** - Route issues to the right developers

## Phased Implementation Plan

### Phase 1: Foundation & MVP (8-10 weeks)
**Goal**: Basic integration with core error tracking features

#### 1.1 Authentication & Connection (Week 1-2)
- [ ] Implement ticket-based authentication (12-hour default TTL)
  - Support `p4 login -a` for ticket generation
  - Store tickets securely using P4TICKETS environment variable
  - Implement ticket refresh before expiration
- [ ] SSL/TLS connection support (TLS 1.2 default, 1.3 optional)
  - Handle P4SSLDIR certificate storage
  - Implement P4TRUST fingerprint verification
  - Support ssl:hostname:port format for P4PORT
- [ ] Support both Perforce Cloud and self-hosted servers
  - Handle security levels 0-4 (ticket mandatory at level 4+)
  - Support Active Directory/LDAP authentication
- [ ] Repository/depot selection during setup
- [ ] Connection validation and testing

#### 1.2 Stack Trace Linking (Week 3-4)
- [ ] Map Sentry file paths to P4 depot paths
- [ ] Generate P4V/Swarm URLs for source viewing
- [ ] Implement code mapping configuration UI
- [ ] Support branch/stream specifications

#### 1.3 Basic Commit Context (Week 5-6)
- [ ] Fetch changelist information via P4 API
- [ ] Display suspect changelists on issues
- [ ] Show changelist author and description
- [ ] Link to P4V or Swarm for changelist details

#### 1.4 Release Association (Week 7-8)
- [ ] Map Sentry releases to P4 labels/changelists
- [ ] Display changelists in release view
- [ ] Support changelist range queries
- [ ] Basic release diffing

#### 1.5 Testing & Documentation (Week 9-10)
- [ ] Integration testing with test P4 server
- [ ] Documentation for setup and configuration
- [ ] Beta customer onboarding
- [ ] Performance testing with large depots

**Deliverable**: Working integration supporting error tracking with source context

### Phase 2: Enhanced Features (6-8 weeks)
**Goal**: Add developer workflow features

#### 2.1 Code Ownership (Week 1-2)
- [ ] Support CODEOWNERS file in P4 depot
- [ ] Parse P4 file ownership from depot metadata
- [ ] Auto-assign issues based on file ownership
- [ ] Team mapping between Sentry and P4

#### 2.2 Advanced Commit Context (Week 3-4)
- [ ] Implement file blame via `p4 annotate`
  - Use `-c` option for changelist numbers
  - Use `-u` option for user and date information
  - Parse revision numbers from first column
- [ ] Enhanced suspect commit algorithm using `p4 filelog`
  - Extract `#rev change chnum action on date by user@client` format
  - Support `-l` for full changelist descriptions
  - Implement `-m` for limiting history depth
- [ ] Support for P4 streams and branches
  - Handle stream paths vs classic depot paths
  - Support view specifications and exclusions
- [ ] Historical changelist analysis

#### 2.3 Webhook Integration (Week 5-6)
- [ ] P4 trigger integration for real-time updates
  - Implement change-commit triggers for submission events
  - Handle trigger failures gracefully
  - Support proxy/replica environments
- [ ] Changelist submission notifications
- [ ] Auto-resolve issues via changelist descriptions
  - Parse "fixes <SENTRY-ID>" patterns in descriptions
- [ ] Swarm REST API integration (if applicable)
  - Use API v11+ (v9 minimum for 2022.2+)
  - Implement review notifications via `/api/v11/reviews` endpoint
  - Support comment creation via `/api/v11/comments`

#### 2.4 Performance Optimization (Week 7-8)
- [ ] Caching layer for P4 API responses
- [ ] Batch operations for large queries
- [ ] Connection pooling for self-hosted servers
- [ ] Rate limiting and retry logic

**Deliverable**: Full-featured integration comparable to GitHub

### Phase 3: Advanced Capabilities (8-10 weeks)
**Goal**: Premium features and AI capabilities

#### 3.1 Derived Code Mappings (Week 1-3)
- [ ] Auto-discover code mappings from stack traces
- [ ] P4 depot tree traversal and caching
- [ ] File pattern matching algorithms
- [ ] Multi-depot support

#### 3.2 PR/Review Integration (Week 4-6)
- [ ] Swarm review integration (if applicable)
- [ ] Comment on reviews with issue links
- [ ] Track review status in Sentry
- [ ] Link issues to pending changes

#### 3.3 AI Autofix Foundation (Week 7-10)
- [ ] Read-only repository analysis
- [ ] Code context extraction for AI
- [ ] Changelist creation API integration
- [ ] Basic fix suggestion workflow

**Deliverable**: Advanced features for power users

## Technical Requirements

### Perforce API Requirements

#### Essential APIs (Phase 1)
- `p4 login` / authentication
- `p4 depots` / list available depots
- `p4 changes` / fetch changelists
- `p4 describe` / changelist details
- `p4 files` / file listing
- `p4 print` / file content

#### Advanced APIs (Phase 2-3)
- `p4 annotate` / file blame
- `p4 filelog` / file history
- `p4 fstat` / file metadata
- `p4 dirs` / directory listing
- `p4 triggers` / webhook setup
- Swarm REST API (optional)

### Architecture Decisions

1. **Connection Management**
   - **P4Python Implementation**:
     - Use `p4.disable_tmp_cleanup()` for multi-threaded connections
     - Implement thread-local storage pattern for per-thread connections
     - Single P4 instance can send multiple commands after connect()
   - **P4Java Alternative**:
     - Use IOptionsServer (partially thread-safe)
     - Consider one IOptionsServer per thread for heavy loads
     - Avoid changing authentication state during concurrent operations
   - Implement credential storage with encryption
   - Support multiple P4 server configurations

2. **Data Caching**
   - Cache depot structure for code mapping
   - Cache changelist metadata
   - Implement TTL-based cache invalidation
   - Consider P4 broker for additional caching layer

3. **Scalability**
   - Queue long-running P4 operations
   - Implement pagination for large result sets
   - Rate limit P4 API calls
   - Use P4 replicas for read operations where possible

## Open Questions & Risks

### Technical Questions
1. How to handle P4 streams vs classic depots?
2. Best approach for large binary file handling?
3. Optimal caching strategy for depot metadata?
4. How to support P4 proxies and replicas?

### Business Questions
1. Swarm integration priority?
2. Support for P4 shelved changes?
3. Integration with P4 access control?
4. Licensing requirements for P4 API usage?

### Risks & Mitigations
- **Risk**: P4 API performance with large depots
  - *Mitigation*: Aggressive caching, pagination, async operations

- **Risk**: Authentication complexity for self-hosted
  - *Mitigation*: Support multiple auth methods, clear documentation

- **Risk**: Limited P4 API compared to Git
  - *Mitigation*: Creative workarounds, partnership with Perforce

## Success Metrics

### Phase 1 Success Criteria
- Successfully connect to P4 server
- Link stack traces to source code
- Identify suspect changelists
- 95% uptime for integration

### Phase 2 Success Criteria
- Auto-assign 80% of issues correctly
- Reduce mean time to resolution by 20%
- Support 100+ concurrent P4 connections

### Phase 3 Success Criteria
- Auto-discover code mappings for 90% of projects
- Generate fix suggestions for 30% of issues
- Support enterprise-scale deployments

## Resource Requirements

### Team Composition
- 2 Backend Engineers (P4 expertise preferred)
- 1 Frontend Engineer
- 1 DevOps/Infrastructure Engineer
- 0.5 Product Manager
- 0.5 Technical Writer

### Infrastructure
- Test P4 server environment
- Swarm test instance (optional)
- CI/CD pipeline updates
- Monitoring and alerting setup

## Next Steps

1. **Validate with Perforce team** - Review API capabilities and limitations
2. **Customer feedback** - Interview 3-5 game dev teams using P4
3. **Technical spike** - Prototype P4 authentication and basic API calls
4. **Refine estimates** - Update timeline based on spike findings
5. **Kickoff Phase 1** - Begin implementation of MVP features

## Appendix A: P4 vs Git Terminology Mapping

| Git | Perforce | Notes |
|-----|----------|-------|
| Commit | Changelist | Atomic unit of change |
| Repository | Depot | Top-level container |
| Branch | Stream/Branch | Branching mechanism |
| Pull Request | Review (Swarm) | Code review process |
| Clone | Sync | Get files from server |
| Tag | Label | Mark specific versions |

## Appendix B: Integration Patterns from Existing Tools

### Jenkins P4Plugin
- Uses P4Java API for robust Java integration
- Implements Groovy DSL for pipeline workflows
- Maintains connection pooling for multiple workspaces
- Supports hybrid Git/P4 workspaces

### TeamCity Integration
- Uses Commit Status Publisher for build notifications
- Integrates with Swarm tests section
- Posts results to review comments
- Triggers builds on shelved changes

### Key Patterns to Adopt
1. **Connection reuse**: Single connection for multiple commands
2. **Async operations**: Queue heavy operations to avoid blocking
3. **Hybrid support**: Allow mixing P4 and Git repositories
4. **Event-driven**: Use triggers for real-time updates
5. **Graceful degradation**: Work without Swarm if not available

## Appendix C: Example P4 API Calls

```bash
# Authenticate
p4 -p server:port login

# List depots
p4 depots

# Get recent changelists
p4 changes -m 50 //depot/path/...

# Get changelist details
p4 describe -s 12345

# Get file content
p4 print //depot/path/file.py#head

# Get file blame
p4 annotate -c //depot/path/file.py

# Get file history
p4 filelog -m 20 //depot/path/file.py

# Get file metadata
p4 fstat //depot/path/file.py

# Setup trigger
p4 triggers -i < trigger_spec.txt
```

## Appendix D: P4Python Implementation Example

```python
from P4 import P4

class PerforceConnection:
    def __init__(self, port, user, password):
        self.p4 = P4()
        self.p4.port = port  # e.g., "ssl:perforce.example.com:1666"
        self.p4.user = user
        self.p4.password = password

        # For multi-threaded usage
        self.p4.disable_tmp_cleanup()

    def connect(self):
        try:
            self.p4.connect()
            self.p4.run_login()
            return True
        except Exception as e:
            print(f"Connection failed: {e}")
            return False

    def get_recent_changes(self, depot_path, max_changes=50):
        """Fetch recent changelists for a depot path"""
        try:
            changes = self.p4.run_changes("-m", str(max_changes),
                                        f"{depot_path}/...")
            return changes
        except Exception as e:
            print(f"Error fetching changes: {e}")
            return []

    def get_file_blame(self, file_path):
        """Get blame information for a file"""
        try:
            # -c for changelist, -u for user info
            blame = self.p4.run_annotate("-c", "-u", file_path)
            return blame
        except Exception as e:
            print(f"Error getting blame: {e}")
            return []

    def disconnect(self):
        if self.p4.connected():
            self.p4.disconnect()

# Usage example
p4conn = PerforceConnection("ssl:server:1666", "user", "pass")
if p4conn.connect():
    changes = p4conn.get_recent_changes("//depot/main")
    p4conn.disconnect()
```

## Appendix E: Swarm API Integration Example

```python
import requests
from requests.auth import HTTPBasicAuth

class SwarmAPI:
    def __init__(self, base_url, username, password):
        self.base_url = base_url
        self.auth = HTTPBasicAuth(username, password)
        self.api_version = "v11"

    def get_review(self, review_id):
        """Get review details"""
        url = f"{self.base_url}/api/{self.api_version}/reviews/{review_id}"
        response = requests.get(url, auth=self.auth)
        return response.json() if response.ok else None

    def add_comment(self, review_id, comment_text):
        """Add a comment to a review"""
        url = f"{self.base_url}/api/{self.api_version}/comments"
        data = {
            "topic": f"reviews/{review_id}",
            "body": comment_text,
            "context": {
                "review": review_id
            }
        }
        response = requests.post(url, json=data, auth=self.auth)
        return response.json() if response.ok else None

    def update_test_status(self, review_id, status, url=None):
        """Update test status in Swarm"""
        endpoint = f"{self.base_url}/api/{self.api_version}/reviews/{review_id}/tests"
        data = {
            "status": status,  # pass, fail, running
            "url": url  # Optional link to test results
        }
        response = requests.post(endpoint, json=data, auth=self.auth)
        return response.ok
```