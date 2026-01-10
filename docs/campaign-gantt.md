# Campaign Gantt (3-party)

```mermaid
gantt
  title Map Dot Media - Universal Influencer Campaign (3-Party)
  dateFormat YYYY-MM-DD
  axisFormat %b %d
  excludes weekends

  section Client
  Discovery and alignment                :c1, 2026-01-12, 5d
  Gate 1 Approve scope and sign          :milestone, cgate1, after c1, 0d
  Review shortlist and feedback          :c2, 2026-01-19, 3d
  Gate 2 Approve outreach list           :milestone, cgate2, after c2, 0d
  Approve final roster and budget        :c3, 2026-01-24, 3d
  Gate 3 Roster locked                   :milestone, cgate3, after c3, 0d

  section Map Dot Media
  Campaign setup doc                     :m1, 2026-01-12, 4d
  Sourcing and vetting                   :m2, 2026-01-16, 10d
  Outreach and rates                     :m3, 2026-01-26, 7d
  Contracts and scheduling               :m4, 2026-02-02, 7d
  Briefing and production management     :m5, 2026-02-09, 10d
  Posting and analytics capture          :m6, 2026-02-19, 10d
  Reporting and creator bench update     :m7, 2026-03-02, 5d

  section Influencers
  Reply and share email                  :i1, 2026-01-26, 5d
  Send rates and availability            :i2, after i1, 3d
  Produce draft content                  :i3, 2026-02-09, 10d
  Post or deliver final assets           :i4, 2026-02-19, 10d
  Send 7 day analytics screenshots       :i5, 2026-03-01, 5d
