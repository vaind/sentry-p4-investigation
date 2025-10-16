# Perforce/Sentry Integration - MVP Plan

## Executive Summary

Based on technical analysis, the most valuable MVP approach focuses on **Release Tracking** as the foundation, enabling accurate **Version-Aware Stack Trace Linking**. Without release tracking, all other features would show incorrect information.

## Core Insight

**The Problem**: When an error occurs in production, developers need to see the code **as it was when deployed**, not the current HEAD version. This requires mapping Sentry releases to P4 changelists.

## MVP Scope (4-5 weeks)

### Phase 1: Release Tracking (Week 1-2)
**Goal**: Associate Sentry releases with P4 changelists

#### Implementation
```python
def associate_release(sentry_release_name, p4_changelist):
    """
    Called during deployment (via CI/CD or manually)
    Maps: release_v1.2.3 → changelist 12345
    """
    store_mapping(sentry_release_name, p4_changelist)
```

#### Deliverables
- [ ] API endpoint to register release-changelist mapping
- [ ] Display P4 changelist in Sentry release page
- [ ] Basic UI: "Release v1.2.3 (P4 Changelist: 12345)"

#### Value
- Developers can immediately identify which P4 changelist is in production
- Foundation for all version-aware features
- Can be integrated into existing CI/CD pipelines

### Phase 2: Version-Aware Stack Traces (Week 3-4)
**Goal**: Link errors to the correct version of source code

#### Implementation
```python
def create_source_link(error_context):
    # Get changelist for this error's release
    release = error_context.release  # e.g., "v1.2.3"
    changelist = get_changelist_for_release(release)

    # Generate P4V URL with specific version
    file_path = error_context.filename
    line_num = error_context.line_number

    return f"p4v://{server}/{file_path}@{changelist}#{line_num}"
```

#### Deliverables
- [ ] Generate P4V URLs with changelist versions
- [ ] "Open in P4V" button on stack traces
- [ ] Fallback to HEAD if no release mapping exists
- [ ] Support for both classic depots and streams

#### Value
- One-click navigation from error to exact source code
- Shows code as it was when error occurred
- Dramatically reduces debugging time

### Phase 3: Basic Suspect Commits (Week 5)
**Goal**: Show what changed since the release

#### Implementation
```python
def get_suspect_changes(release_name, error_file):
    """Show changes to error file since release"""
    changelist = get_changelist_for_release(release_name)

    # Get changes after release
    changes = p4.run("changes", f"{error_file}@{changelist},#head")
    return changes[:5]  # Top 5 most recent changes
```

#### Deliverables
- [ ] List recent changes to files in stack trace
- [ ] Display changelist author and description
- [ ] Link to P4V for full changelist details

#### Value
- Immediately identifies potential causes
- Shows who might know about recent changes
- Accelerates root cause analysis

## Technical Requirements

### Authentication
- Ticket-based authentication (12-hour TTL)
- SSL support for secure connections
- Service account with read permissions

### P4 Commands Used
```bash
# Phase 1
p4 describe -s {changelist}  # Get changelist details

# Phase 2
p4 print {file}@{changelist}  # Get file at version
p4 files {file}@{changelist}  # Verify file exists

# Phase 3
p4 changes -m 5 {file}@{cl},#head  # Recent changes
```

### API Choice
- **Recommended**: P4Python (native Python support)
- **Alternative**: REST API via command wrapper

## Success Metrics

### Week 2 Checkpoint
- [ ] Can associate release with P4 changelist
- [ ] Changelist visible in Sentry UI
- [ ] Beta customer can validate mapping

### Week 4 Checkpoint
- [ ] Stack traces link to correct P4 version
- [ ] P4V opens to exact line of error
- [ ] 90% of errors have version context

### Week 5 Checkpoint
- [ ] Suspect changes shown for errors
- [ ] Average time to identify cause reduced by 50%
- [ ] 3+ beta customers actively using

## Deployment Plan

### Week 1-2: Foundation
1. Deploy release tracking API
2. Update CI/CD to call API during deployment
3. Validate with one beta customer

### Week 3-4: Core Features
1. Enable stack trace linking for beta customers
2. Gather feedback on P4V integration
3. Refine URL generation based on depot types

### Week 5: Enhancement
1. Add suspect commits feature
2. Full beta rollout (5-10 customers)
3. Collect metrics and feedback

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| No release mapping exists | Fallback to HEAD with warning |
| Large changelists slow | Cache changelist metadata |
| P4V not installed | Provide web fallback (Swarm) |
| Authentication expires | Implement automatic ticket renewal |

## Resource Requirements

### Team
- 1 Backend Engineer (P4 experience preferred)
- 0.5 Frontend Engineer (Week 3-4)
- 0.5 DevOps (CI/CD integration)

### Infrastructure
- P4 test server with sample data
- Service account with appropriate permissions
- Beta customer P4 instances for testing

## Next Steps

1. **Immediate**: Set up P4 development environment
2. **Week 1**: Implement release tracking API
3. **Week 2**: Deploy to staging, begin beta recruitment
4. **Week 3**: Start stack trace linking development
5. **Week 5**: Beta launch with 5-10 customers

## Why This Approach Wins

1. **Fastest Time to Value**: Working integration in 2 weeks
2. **Accurate Information**: Shows correct code versions
3. **Low Risk**: Simple implementation, proven patterns
4. **High Impact**: Every developer benefits immediately
5. **Foundation for Growth**: Enables all future features

## Budget Estimate

- Development: 1.5 engineers × 5 weeks = **7.5 engineer-weeks**
- Testing/QA: 0.5 engineer × 5 weeks = **2.5 engineer-weeks**
- **Total: 10 engineer-weeks** (~$40-50K at typical rates)

## Contact

For questions or to join the beta program, contact: [integration-team@sentry.io]

---

*This MVP delivers maximum value with minimum complexity, providing a solid foundation for future enhancements while solving immediate developer pain points.*
