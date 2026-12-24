# Performance Testing Checklist

> Moved from additional-resources.md as part of splitting that file into topic checklists.

## Load Testing
- [ ] Peak load scenarios identified
- [ ] Concurrent user limits tested
- [ ] Response time benchmarks
- [ ] Resource utilization monitoring
- [ ] Database performance
- [ ] Cache effectiveness
- [ ] CDN performance

## Stress Testing
- [ ] System breaking points identified
- [ ] Recovery testing
- [ ] Graceful degradation
- [ ] Error handling under load
- [ ] Memory leaks
- [ ] Connection pool behavior

## Metrics to Monitor
- Response Times
  - [ ] Average response time
  - [ ] Peak response time
  - [ ] 90th percentile
  - [ ] Page load time
- Server Metrics
  - [ ] CPU usage
  - [ ] Memory usage
  - [ ] Disk I/O
  - [ ] Network I/O
- Application Metrics
  - [ ] Error rates
  - [ ] Throughput
  - [ ] Concurrent users
  - [ ] Session duration

## Related Checklists
- [Security testing checklist](security-testing-checklist.md)
- [Database testing guidelines](database-testing-guidelines.md)
- [Performance criteria in the API test template](api-test-template.md)
