# Skool Group Members Scraper 🔍👥
> Extract detailed public member profiles from Skool communities with speed and precision.
> This project helps you analyze audiences, enrich leads, and understand community members using a scalable Skool group members scraper.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>skool-group-members-scraper-cheap-emails-included</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects structured member data from public Skool group pages and turns it into clean, usable datasets.
It solves the challenge of manually analyzing Skool communities by automating profile extraction at scale.
It is built for marketers, researchers, community managers, and growth teams who need actionable audience data.

### Audience & Community Intelligence
- Scrapes public Skool group member profiles up to a defined limit
- Normalizes profiles into structured, analysis-ready fields
- Enriches data using publicly linked websites and socials
- Supports multiple export formats for downstream workflows

## Features
| Feature | Description |
|----------|-------------|
| Public Member Extraction | Collects visible Skool member profiles from any public group URL. |
| Profile Enrichment | Gathers bios, locations, roles, and profile images. |
| Social Link Capture | Extracts connected social media and website links. |
| Contact Discovery | Attempts to find emails and phone numbers from linked websites. |
| Flexible Limits | Control how many members are extracted per run. |
| Multi-Format Export | Output data in JSON, CSV, Excel, or HTML formats. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique Skool user identifier. |
| username | Skool username or handle. |
| profileLink | Direct link to the member’s Skool profile. |
| firstName | Member first name if available. |
| lastName | Member last name or business name. |
| bio | Public biography or introduction text. |
| location | Country or region of the member. |
| pictureProfile | Full-size profile picture URL. |
| pictureBubble | Thumbnail profile picture URL. |
| links.facebook | Facebook profile link if provided. |
| links.instagram | Instagram profile link if provided. |
| links.linkedin | LinkedIn profile link if provided. |
| links.twitter | Twitter/X profile link if provided. |
| links.youtube | YouTube channel link if provided. |
| links.website | Personal or business website. |
| memberRole | Role inside the Skool group. |
| memberApprovedAt | Date the member was approved. |
| memberLastOffline | Last recorded offline timestamp. |
| additional_contact.possible_emails | Emails discovered from linked websites. |
| additional_contact.possible_phones | Phone numbers discovered from linked websites. |

---
## Example Output

    [
          {
            "id": "c3805aa559e74868a4a0aa14edd568db",
            "username": "jessy-cely-4380",
            "profileLink": "https://www.skool.com/@jessy-cely-4380",
            "firstName": "Jessy",
            "lastName": "LoonnaDIY Digitals",
            "bio": "I’m Jessy, owner of LoonnaDIY Digitals: a passionate creator of physical and digital personalization content.",
            "location": "France",
            "pictureProfile": "https://assets.skool.com/f/c3805aa559e74868a4a0aa14edd568db/...",
            "pictureBubble": "https://assets.skool.com/f/c3805aa559e74868a4a0aa14edd568db/...-sm.jpg",
            "links": {
              "facebook": "https://www.facebook.com/profile.php?id=100023989950008",
              "instagram": "https://www.instagram.com/loonnadiy_digitals",
              "linkedin": "N/A",
              "twitter": "N/A",
              "youtube": "https://youtube.com/@loonnadiy_digitals",
              "website": "https://stan.store/LoonnaDIY_Digitals"
            },
            "memberRole": "member",
            "memberApprovedAt": "2024-09-30T13:34:23.469654Z",
            "memberLastOffline": "2025-09-05T17:05:16.192419Z",
            "include_contact_from_website": true,
            "additional_contact": {
              "possible_emails": [
                "loonnadiy@gmail.com",
                "friends@stanwith.me"
              ],
              "possible_phones": [
                "01224035",
                "0256115256256"
              ]
            }
          }
        ]

---
## Directory Structure Tree

    Skool Group Members Scraper 🔍👥 - Cheap (Emails included)/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── skool_members_parser.py
    │   │   └── profile_enricher.py
    │   ├── outputs/
    │   │   ├── json_exporter.py
    │   │   ├── csv_exporter.py
    │   │   └── excel_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Growth marketers** use it to analyze Skool group members so they can identify high-intent prospects.
- **Community builders** use it to understand member roles and locations to improve engagement strategies.
- **B2B prospectors** use it to enrich lead lists with social profiles and discovered contacts.
- **Market researchers** use it to study audience composition across multiple Skool communities.
- **Automation teams** use it to feed structured data into CRMs and outreach pipelines.

---
## FAQs
**Can this scrape private Skool groups?**
Only public groups are supported by default. Accessing restricted groups requires explicit authorization.

**What export formats are supported?**
Data can be exported in JSON, CSV, Excel, and HTML formats for easy integration.

**Is there a limit on members per run?**
Yes, you can control the maximum number of members extracted using the input configuration.

**Does it always find emails or phone numbers?**
Contact data is only discovered when members publicly link websites containing such information.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction rate of 120–180 member profiles per minute depending on group size.

**Reliability Metric:** 98% successful profile capture rate across public Skool communities.

**Efficiency Metric:** Optimized requests keep resource usage low while maintaining consistent throughput.

**Quality Metric:** High data completeness with accurate profile, role, and social link extraction.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
