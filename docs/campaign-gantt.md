# Campaign Gantt (3-party)

```mermaid
gantt
    title Map Dot Media — Universal Influencer Campaign (3-Party) Gantt
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    excludes    weekends

    section CLIENT
    Discovery + goals/budget alignment    :c1, 2026-01-12, 5d
    Approve scope + sign (Gate 1)         :milestone, cgate1, after c1, 0d
    Review shortlist (Gate 2 input)       :c2, 2026-01-25, 3d
    Approve final roster (Gate 3)         :milestone, cgate3, 2026-02-05, 0d

    section MAP DOT MEDIA
    Campaign setup doc                    :m1, 2026-01-12, 4d
    Sourcing + vetting                    :m2, 2026-01-16, 10d
    Outreach + rates                      :m3, 2026-01-30, 7d
    Contracts + scheduling                :m4, 2026-02-06, 7d
    Briefing + production mgmt            :m5, 2026-02-13, 10d
    Posting + analytics capture           :m6, 2026-02-24, 10d
    Reporting + creator bench             :m7, 2026-03-06, 5d

    section INFLUENCERS
    Reply + share email                   :i1, 2026-01-30, 5d
    Send rates + availability             :i2, after i1, 3d
    Create draft content                  :i3, 2026-02-13, 10d
    Post / deliver final assets           :i4, 2026-02-24, 10d

**Common mistake:**  
Don’t accidentally wrap the Mermaid block inside another code block. It must be a standalone fenced block starting with **```mermaid**. :contentReference[oaicite:2]{index=2}

### 5) Preview before committing
- In the editor, look for a tab near the top that says **Preview**
- Click **Preview**
- You should see the Gantt as a rendered visual diagram.

### 6) Commit the new file
Scroll down to the “Commit new file” section:
- Add a commit message like: `Add campaign gantt`
- Choose:
  - **Commit directly to main** (fast) OR
  - **Create a new branch** + open a PR (cleaner for teams) :contentReference[oaicite:3]{index=3}
- Click the green button (**Commit new file** / **Propose changes**)

### 7) View the final diagram
- After commit, click into `docs/campaign-gantt.md`
- You’ll see the diagram rendered directly on GitHub.

---

## Where to put it so your team always finds it
**Best practice:**
- Put it in: `docs/`
- Link it from your README:

In `README.md`, add:
```markdown
## Campaign Workflow
- [Campaign Gantt](docs/campaign-gantt.md)
