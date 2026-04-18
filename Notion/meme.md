I learned how to manage a Kubernetes environment from my local machine.

## Aptitude Self-Review

### Strengths

- Strong problem-solving skills
- Quick learner
- Attention to detail

### Areas for Improvement

- Time management
- Communication skills
- Delegation

### Goals

- Improve time management by using a productivity tool and creating a schedule
- Take a course on effective communication
- Practice delegating tasks to team members to improve leadership skills

  

  

Wellframe is unique for me because this is my first experience on health industry. first experience on public cloud and first time working on full agile process. from beginning to end on a features. I just need open my mind and absorb the skills which might help on this company.

  

so companion is for outpatient

  

This refers to the time period that triggers a token refresh before it expires.

I didn't notice the first email.

  

```Mermaid
sequenceDiagram
browser->>gcpshengjie_account_service: (shengjie-dev.vivihealth.com)
gcpshengjie_account_service->>shengjie_local: (telepresence)
shengjie_local->>gcpshengjie_account_service: (response)
gcpshengjie_account_service->>browser: response
```

```Mermaid
sequenceDiagram
  browser->>account-service: https://dev-app.viviclinic.com
  account-service->>browser: response
```

  

  

@everyone, we will start competing testing on staging. Let me explain the routine we follow to minimize overlap:

If you are merging code from a branch to the master branch, you usually don't need to book time. However, don’t merge at the time staging booked. I’ll explain what’s booked. Send a message in the channel so other developers can merge your changes. Otherwise, staging might not see your changes if others do deployment from the branch.

If you want to test for yourself, do it on DEV, not on staging. Staging is for QA testing.

To test on staging, deploy from your git branch. Chat with QA (David, Ezra, or whoever you want to test with) to ensure they are available at the time you want to do testing.

Book a meeting with the QA you chatted with and add the meeting room "Staging Testing" to the attendance. Whoever owns the room owns the staging environment during that time period. You don't have to ask permission in the channel to deploy to staging if you own the "staging testing" room.

QA should test the feature during the meeting booked in Outlook. The testing results done outside of the time windows of the meeting are not trustworthy because the code might be overwritten.

Please respect time booked by others and don't deploy to or merge code to staging unless you have checked with the owner.