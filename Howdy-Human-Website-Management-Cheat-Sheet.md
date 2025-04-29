<html>
<head>

</head>
<body>


<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h1><b>🚀Howdy Human Website Management Cheat Sheet </b></h1></span></p>
<p class="p3"><br></p>

<p class="p2"><span class="s2"><h2><b>📚 How to Know What to Do When…</b></h2></span></p>



Situation | What to Update
-- | --
Add a new Value to the dictionary | Edit values-en.json, re-upload (no code changes needed)
Change layout/design (e.g., new card styles) | Edit style.css, minor tweaks in script.js if needed
Improve how filtering/searching behaves | Edit script.js inside filterValues() and setupSearch()
Launch Spanish (not “Coming soon”) | Create values-es.json, update fetchValues() logic
Add new filters/tags automatically | Update how filters build in initializeValuesDictionary()
Adjust Expand/Collapse button behavior | Edit setupExpandCollapseControls() in script.js
Update GA tracking code | Edit <head> section in index.html


<p class="p1"><br></p>
<p class="p2"><span class="s1">🏷️</span><b> When to Use What Commit Label</b><b></b></p>
<p class="p3"><br></p>

Label | When to Use
-- | --
feat: | New user-facing feature (e.g., new search tool)
fix: | Bug fixes (e.g., JSON load error, button broken)
style: | Visual-only changes (CSS, spacing, no logic)
refactor: | Clean up code without changing behavior
chore: | Maintenance (e.g., configs, minor updates)
docs: | Documentation updates only (README, comments)


⸻

📆 Golden Reminders
	•	⚡ Before committing: Check browser Console for red errors
	•	✅ Before pushing live: Hard refresh your site (clear cache fully `shift + ctrl + F5`
	•	🚀 Commit style: Use present tense (add, fix, update)
	•	🧵 If stuck: It’s okay to WIP: something broken and fix after
	•	📚 Backup your values JSON before major edits!




<p class="p1"><span class="s1">🗂️</span><b> Files That Matter Most</b><b></b></p>
<p class="p2"><br></p>

File | Purpose
-- | --
/index.html | Layout and page structure
/style.css | Styling, design details
/script.js | All interactive behaviors
/values-en.json | Main English dictionary data
/values-es.json | Future Spanish dictionary data


<p class="p1"><span class="s1">📝</span><b> Sample Final Commit Messages</b><b></b></p>
<p class="p2"><br></p>

Situation | Commit Message Example
-- | --
Initial setup | chore: initial site deployment
HTML edits | fix: correct meta tags and script order in index.html
JSON update | fix: correct JSON syntax in values-en.json
Script fix | fix: await fetchValues before UI init
New feature | feat: add expand/collapse all cards functionality
Visual tweak | style: improve hover effect on value cards
Documentation | docs: add deployment checklist to project notes


<p class="p2"><br></p>



</body>
</html>