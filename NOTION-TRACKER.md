# 🎯 Field Exploration Tracker — Notion Import Guide

Copy each section below into Notion as separate pages/databases.

---

## 📊 DATABASE 1: Weekly Reflection Log

**Type**: Table Database  
**Properties**:
| Property | Type | Options |
|----------|------|---------|
| Week | Number | 1-14 |
| Field | Select | Backend, Data, ML/AI, Frontend, DevOps, Security, Mobile |
| Date | Date | |
| Tutorial Done | Checkbox | |
| Build Done | Checkbox | |
| Deployed URL | URL | |
| Enjoyment | Number | 1-5 |
| Aptitude | Number | 1-5 |
| Market | Number | 1-5 |
| Long-Term | Number | 1-5 |
| Portfolio | Number | 1-5 |
| **Weighted Score** | Formula | `prop("Enjoyment")*0.3 + prop("Aptitude")*0.25 + prop("Market")*0.2 + prop("Long-Term")*0.15 + prop("Portfolio")*0.1` |
| Reflection Link | URL | Link to reflection markdown |
| Time Spent (hrs) | Number | |
| Key Learnings | Text | |
| Notes | Text | |

**Views**:
- Table (default)
- Board by Field
- Calendar by Date
- Gallery (for project screenshots)

---

## 📊 DATABASE 2: Field Decision Matrix

**Type**: Table Database  
**Properties**:
| Property | Type | Options |
|----------|------|---------|
| Field | Title | |
| Enjoyment (30%) | Number | 1-5 |
| Aptitude (25%) | Number | 1-5 |
| Market Demand (20%) | Number | 1-5 |
| Long-Term Interest (15%) | Number | 1-5 |
| Portfolio Strength (10%) | Number | 1-5 |
| **Weighted Score** | Formula | `prop("Enjoyment (30%)")*0.3 + prop("Aptitude (25%)")*0.25 + prop("Market Demand (20%)")*0.2 + prop("Long-Term Interest (15%)")*0.15 + prop("Portfolio Strength (10%)")*0.1` |
| Rank | Formula | `if(prop("Weighted Score") >= 4, "🥇 Top Pick", if(prop("Weighted Score") >= 3.5, "🥈 Strong Contender", "🥉 Explore More"))` |
| Pros | Text | |
| Cons | Text | |
| Deep-Dive Plan | Text | |

---

## 📊 DATABASE 3: Project Portfolio Tracker

**Type**: Table Database  
**Properties**:
| Property | Type | Options |
|----------|------|---------|
| Project Name | Title | |
| Field | Select | Backend, Data, ML/AI, Frontend, DevOps, Security, Mobile |
| Week | Number | 1-14 |
| GitHub Repo | URL | |
| Live Demo | URL | |
| Tech Stack | Multi-select | Go, Java, Python, React, Flutter, K8s, PostgreSQL, etc. |
| Complexity | Select | Tutorial, Extended, Original |
| Status | Select | In Progress, Deployed, Polished, Archived |
| Lines of Code | Number | |
| Time Invested (hrs) | Number | |
| Showcase Ready | Checkbox | |
| Key Achievement | Text | |

---

## 📊 DATABASE 4: Resources & Links

**Type**: Table Database  
**Properties**:
| Property | Type | Options |
|----------|------|---------|
| Resource Name | Title | |
| Field | Select | Backend, Data, ML/AI, Frontend, DevOps, Security, Mobile, General |
| Type | Select | Tutorial, Course, Book, Practice, Reading, Tool, Community |
| URL | URL | |
| Cost | Select | Free, Freemium, Paid |
| Priority | Select | Must Do, Should Do, Nice to Have |
| Completed | Checkbox | |
| Notes | Text | |

**Pre-populated Resources** (copy these rows):

| Resource Name | Field | Type | URL | Cost | Priority |
|--------------|-------|------|-----|------|----------|
| Go by Example | Backend | Tutorial | https://gobyexample.com | Free | Must Do |
| Spring Boot Guides | Backend | Tutorial | https://spring.io/guides | Free | Must Do |
| FastAPI Tutorial | Backend | Tutorial | https://fastapi.tiangolo.com/tutorial | Free | Must Do |
| LeetCode | Backend | Practice | https://leetcode.com | Freemium | Must Do |
| SystemDesign.school | Backend | Course | https://systemdesign.school | Paid | Should Do |
| Mode SQL Tutorial | Data | Tutorial | https://mode.com/sql-tutorial | Free | Must Do |
| dbt Learn | Data | Course | https://learn.getdbt.com | Free | Must Do |
| Airflow Tutorial | Data | Tutorial | https://airflow.apache.org/docs/apache-airflow/stable/tutorial.html | Free | Must Do |
| LeetCode SQL 50 | Data | Practice | https://leetcode.com/studyplan/top-sql-50 | Free | Must Do |
| Fast.ai Course | ML/AI | Course | https://course.fast.ai | Free | Must Do |
| Kaggle Micro-courses | ML/AI | Course | https://www.kaggle.com/learn | Free | Must Do |
| Hugging Face Course | ML/AI | Course | https://huggingface.co/course | Free | Must Do |
| Papers with Code | ML/AI | Reading | https://paperswithcode.com | Free | Should Do |
| React.dev (Beta) | Frontend | Tutorial | https://react.dev/learn | Free | Must Do |
| Tailwind CSS Docs | Frontend | Tutorial | https://tailwindcss.com/docs | Free | Must Do |
| TypeScript Handbook | Frontend | Reading | https://www.typescriptlang.org/docs | Free | Must Do |
| Frontend Mentor | Frontend | Practice | https://www.frontendmentor.io | Freemium | Should Do |
| KodeKloud K8s | DevOps | Course | https://kodekloud.com/courses | Freemium | Must Do |
| Terraform Learn | DevOps | Tutorial | https://learn.hashicorp.com/terraform | Free | Must Do |
| Prometheus Tutorial | DevOps | Tutorial | https://prometheus.io/docs/tutorials | Free | Must Do |
| Killercoda Labs | DevOps | Practice | https://killercoda.com | Free | Should Do |
| PortSwigger Academy | Security | Tutorial | https://portswigger.net/web-security | Free | Must Do |
| picoCTF | Security | Practice | https://picoctf.org | Free | Must Do |
| OWASP Cheatsheets | Security | Reading | https://cheatsheetseries.owasp.org | Free | Must Do |
| Flutter Codelabs | Mobile | Tutorial | https://codelabs.flutter.dev | Free | Must Do |
| Expo Tutorial | Mobile | Tutorial | https://docs.expo.dev/tutorial/introduction | Free | Must Do |
| DDIA (Book) | General | Book | Designing Data-Intensive Applications | Paid | Must Do |
| System Design Primer | General | Reading | https://github.com/donnemartin/system-design-primer | Free | Must Do |

---

## 📅 DATABASE 5: Weekly Schedule (Calendar View)

**Type**: Calendar Database  
**Properties**:
| Property | Type |
|----------|------|
| Task | Title |
| Field | Select |
| Day | Select (Mon, Tue, Wed, Thu, Fri, Sat, Sun) |
| Type | Select (Tutorial, Reading, Build, Reflection, Rest) |
| Duration (hrs) | Number |
| Completed | Checkbox |

**Recurring Template** (duplicate for each week):
- Mon: Tutorial (3-4 hrs)
- Tue: Tutorial (3-4 hrs)
- Wed: Reading (2 hrs)
- Thu: Build (3-4 hrs)
- Fri: Build (3-4 hrs)
- Sat: Reflection (1 hr)
- Sun: Rest / Light Reading

---

## 📝 PAGE: Master Dashboard

Create a page with linked views of all 5 databases + this content:

### 🎯 This Week's Focus
> **Week X - [Field]**
> - Tutorial: [Link]
> - Reading: [Link]
> - Build Goal: [Description]

### 📈 Progress Overview
- [Linked view: Weekly Reflection Log - Board by Field]
- [Linked view: Field Decision Matrix - sorted by Weighted Score desc]

### 🚀 Project Showcase
- [Linked view: Project Portfolio - filtered by Showcase Ready = true]

### 📚 Resource Queue
- [Linked view: Resources & Links - filtered by Priority = Must Do, Completed = false]

---

## 🔧 HOW TO IMPORT INTO NOTION

### Option A: CSV Import (Decision Matrix)
1. Go to Notion → New Page → Table → Import CSV
2. Select `D:\projects\exploration\decision-matrix.csv`
3. Map columns → Create database

### Option B: Manual Creation (Recommended)
1. Create each database manually using the schemas above
2. Copy the pre-populated resources into Resources database
3. Set up the formulas exactly as written
4. Create linked views on Master Dashboard page

### Option C: Duplicate Template
If you have Notion Plus, duplicate this community template and customize:
- Search "Career Exploration Tracker" in Notion template gallery

---

## 📁 FILE STRUCTURE CREATED

```
D:\projects\exploration\
├── backend\
├── data\
├── ml\
├── frontend\
├── devops\
├── security\
├── mobile\
├── reflections\
│   ├── template.md
│   ├── week01-backend.md
│   ├── week02-backend.md
│   ├── week03-data.md
│   ├── week04-data.md
│   ├── week05-ml.md
│   ├── week06-ml.md
│   ├── week07-frontend.md
│   ├── week08-frontend.md
│   ├── week09-devops.md
│   ├── week10-devops.md
│   ├── week11-security.md
│   ├── week12-security.md
│   ├── week13-mobile.md
│   └── week14-mobile.md (includes FINAL DECISION MATRIX)
├── decision-matrix.csv (for Notion import)
└── NOTION-TRACKER.md (this file)
```

---

## ✅ NEXT ACTIONS

1. **Initialize Git repo**:
   ```bash
   cd D:\projects\exploration
   git init
   git add .
   git commit -m "Initial exploration structure"
   gh repo create field-exploration-2025 --public --source=. --push
   ```

2. **Open Notion** → Create databases per schemas above

3. **Schedule Week 1** in calendar (Mon-Fri 2hr blocks, Sat 1hr, Sun optional)

4. **Pick Backend Language** (Go / Java / Python) — commit for Weeks 1-2

5. **Start Week 1 Monday** 🚀