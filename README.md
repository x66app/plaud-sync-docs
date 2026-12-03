# plaud-sync

plaud-sync is a small personal automation tool. It adds the owner's own voice recordings (MP3) to the owner's own
NotebookLM notebooks through the Gemini Notebook API, once a day, using GitHub Actions.

plaud-sync は、作成者本人の録音データ(MP3)を、Gemini Notebook API を通じて本人の NotebookLM に
1日1回自動で追加する、個人用の小さな自動化ツールです。

- Single user: the owner only. It is not offered to other people.
- Requested permission: `https://www.googleapis.com/auth/notebook` (to create notebooks and add sources in the owner's own account).
- Privacy policy: see [PRIVACY.md](./PRIVACY.md).

- 利用者は作成者本人のみで、他の人には提供していません。
- 要求する権限: `https://www.googleapis.com/auth/notebook`(本人のアカウント内でノートブックを作成し、ソースを追加するため)
- プライバシーポリシー: [PRIVACY.md](./PRIVACY.md) を参照してください。
