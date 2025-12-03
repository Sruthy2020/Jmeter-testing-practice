# Test Scenario Overview
The load test simulates core user actions on the Para Bank website to evaluate system performance and stability under varying loads.

### User Actions Tested
The simulated user flow includes the following main actions:
- Login
- Open an Account
- Transfer Funds
- Logout

### Load Profiles (Thread Groups)
The test plan uses multiple thread groups to simulate different levels of concurrent users, as detailed in the analysis:
- 1 User (TestWith1User) 
- 10 Users (TestWith10User) 
- 50 Users
- 100 Users

## Key Performance Findings (Summary)
The performance analysis indicates that most user actions demonstrated highly stable results across the various thread groups.

### Performance Highlights
- Stability: Login, fund transfer, and logout operations generally passed without problems, showing high stability.
- Throughput: Throughput per second grew linearly with an increasing number of threads. For the 50-user group, the throughput reached 4.9/sec, with an aggregated throughput of 72.76/sec across all test cases, indicating the system handles more requests with more users.
- Response Times (50-User Group):
     - Login Request: The maximum response time was around 540 ms, with an average of 439 ms.
     - Fund Transfer: Proved consistently efficient, with a maximum response time of 217 ms and a median of 199 ms.
     - Logout: Performed without significant slowdowns; the median time reached 384 ms at the peak load.

### Critical Issues (Failures)
- "Open Account" Failures: A few tests failed for the "Open Account" action, primarily due to session expiration.
- Root Cause: Session expiration is thought to happen when the session ID is cleared or the system crashes, pointing to instability at the back-end load level.
- Session Management: The repeated session expiration, especially for "Open Account," suggests a potential limitation in how the server handles sessions under high load.
- Transfer Delays: Some users reported crashes or delays in fund transfers, which suggests that session consistency is not guaranteed under high platform load.
