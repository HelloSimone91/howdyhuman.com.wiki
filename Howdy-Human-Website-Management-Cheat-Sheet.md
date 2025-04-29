<html>
<head>

</head>
<body>


<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h1><b>🚀Howdy Human Website Management Cheat Sheet </b></h1></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h2><b>📋 Before Committing</b></h2></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><b>Check file structure</b><b></b></p>
</li><li>
<p class="p1"><span class="s1"><b>Lint and format</b></span> (indentation, missing semicolons)</p>
</li><li>
<p class="p1"><span class="s1"><b>Remove unused code</b></span> (clean dead code, logs)</p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🔥 Deployment-Specific Checks</b></h2></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>HTML</b></h3></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">Correct <span class="s1">&lt;script&gt;</span> and <span class="s1">&lt;link&gt;</span> order</p>
</li><li>
<p class="p1">&lt;meta charset="UTF-8"&gt;<span class="s1"> and </span>&lt;meta name="viewport"&gt;<span class="s1"> included</span></p>
</li><li>
<p class="p1">No stray or misplaced closing tags</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>CSS</b></h3></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">External stylesheets load properly (Tailwind, FontAwesome)</p>
</li><li>
<p class="p1">Custom <span class="s1">style.css</span> overrides where needed</p>
</li><li>
<p class="p1">Responsive hover/active states working</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>JavaScript</b></h3></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">DOMContentLoaded</span> used properly (only once)</p>
</li><li>
<p class="p1">await fetchValues()<span class="s1"> before </span>initializeValuesDictionary()</p>
</li><li>
<p class="p1">No duplicate function definitions</p>
</li><li>
<p class="p1">Console clear of unexpected errors (except intentional logs)</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>JSON</b></h3></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">Valid syntax (no trailing commas)</p>
</li><li>
<p class="p1">Objects have all 5 fields: <span class="s1">name</span>, <span class="s1">description</span>, <span class="s1">example</span>, <span class="s1">category</span>, <span class="s1">tags</span></p>
</li><li>
<p class="p1"><span class="s1">Files named exactly (</span>values-en.json<span class="s1">, </span>values-es.json<span class="s1">)</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>🧹 Final Polish</b></h2></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">“Coming soon” popup for Spanish toggle working</p>
</li><li>
<p class="p1">Expand/Collapse All button toggles properly</p>
</li><li>
<p class="p1">Related values highlight visually when clicked</p>
</li><li>
<p class="p1">Mobile view checked</p>
</li><li>
<p class="p1">Favicon and page title verified</p>
</li><li>
<p class="p1">(Optional) 404 fallback page tested</p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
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
	•	✅ Before pushing live: Hard refresh your site (clear cache fully)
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