# README

To add a person create a new file (format does not matter but suggest using an identifier like their name). The YAML front matter then contains information currently utilized by the publications page. The `pub_id` should match what the person's reference looks like (e.g. "M Sonnewald" for Maike Sonnewald using `nature.cls`).

Required Keywords:
- `lastname`: Last name
- `firstname`: First name
- `pub_id`: String to identify person in the bibliography
- `role`: Person's role in the group listed in the People page
- `status`: *active*, *visitor* (current visitors) or *alumn* (past members)
- `sort_display`: order to display person on the People page (highest to lowest). Several people can have the same number.
- `image_path`: Person's image. Should be square. Can use otter image (/assests/images/people/otter.jpg).

Optional Keywords:
- `website`: Linked to name on the People page
- `pronouns`
- `visitor: true` for past visitors — adds "(visitor)" after the name in Past members (rendered without photos)

Example:
```
---
lastname: "Sonnewald"
firstname: "Maike"
pub_id: "Sonnewald, M."
role: "Group Leader"
status: "active"
pronouns: "she/her"
sort_display: 4
image_path: /assests/images/people/otter.jpg
website: "https://www.msonnewald.com/"
---
```
