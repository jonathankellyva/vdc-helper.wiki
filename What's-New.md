## Version 1.0.0.0 (2026-02-08)

* Version 1.0.0.0 brings a lot of new things, including bringing back the notifications feature and adding a
  configuration page. The "What's New" page will from now on be included directly in the extension, though,
  so please check that out for more details about all of the new features.

## Version 0.1.3.3 (2026-02-07)

* Temporarily disabled periodic updates of job status, # of responses, etc., since it was conflicting with some
  recent change on the Voices website and would cause the "Reply to Job" button to stop functioning. This feature
  will return in an upcoming version.

## Version 0.1.3.2 (2025-04-09)

* Voices.com made a change that broke the feature that fills in your default response template on the Job Response
  page, but it required only a very simple fix. Still working on maybe fixing the notifications feature though...

## Version 0.1.3.1 (2025-03-24)

* I can't believe I'm saying this barely a week later, but Voices.com has broken the notifications feature yet again,
  so I have disabled it again (hopefully only temporarily again).

## Version 0.1.3.0 (2025-03-16)

* The notifications feature lives again!

* The Alerts dropdown menu content is now scrollable. (Previously, there was no way to see older notifications after
  they go past the bottom edge of the screen.)

* Fixed the Sample Script Pop Out feature on Firefox, which had never worked properly. Nobody has any idea how
  insanely difficult it was to get this seemingly simple feature working on both Chrome and Firefox. ;-)
  In addition to fixing the feature on Firefox, I also made some improvements to how it works (on all browsers):
  * If you edit the script in the main window, the script will also be updated automatically in the pop out window.
  * The pop out windows will automatically resize themselves to accommodate longer scripts.

* On a Job Detail page, the job status, # of responses, etc., are now periodically refreshed automatically.

* Vimeo videos are now embedded in the page, just like is already done for YouTube videos.

* Made several improvements to the Job Response page, mainly adding in many of the same features that have been
  available on the Job Details page:
  * Improved ad licensing tags. (i.e., highlight in-perp ads in red, other ads in green, made ad durations more concise
    and readable, added a GVAA Rate Guide link, etc.)
  * Added a GVAA Rate Guide link next to the Category.
  * Hide empty performance details sections (those that just say, "N/A").

## Version 0.1.2.0 (2025-02-27)

* Fix feature that fills in your default response template. This feature was broken by a recent change to the VDC website.

* Add a Copy link along with the recently added Edit link next to the Sample Script. The Copy link will copy the
  Sample Script to the clipboard.

> ![Sample Script Copy Link](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/sample-script-copy-link.png)

* Also add a Pop Out link to pop out the Sample Script to its own small window. This lets you easily display just the
  script by itself somewhere else, such as on a second monitor or prompter, or next to your DAW.

> ![Sample Script Pop Out](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/sample-script-pop-out.png)

## Version 0.1.1.2 (2025-02-01)

* Sadly, this new version does not come with any new features but instead disables a feature that stopped working
  recently. Voices.com seems to have made a change on their end that prevents the job notifications from working, so I
  have disabled this feature. Hopefully I will be able to find a way to bring it back, but I'm not sure it will be
  possible. So, at least for the time being, the Alerts menu is no longer shown at the top, and the extension no longer
  checks for new job invitations/listens/shortlists. :(

## Version 0.1.1.1 (2025-01-26)

* On the Job Details page, add a View link next to PDF files in the Reference Files section that works like the one
  added for DOCX files. (The files are opened in Google Docs Viewer.) For some reason, the Voices.com site only adds
  a View link for PDF files in the Sample Script section, not the Reference Files section, so this change makes it
  possible to view PDF reference files easily without having to download them.

* On the Statistics page, show listen/shortlist ratios in addition to percentages.

> ![Statistics Ratios](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/stats-with-ratios.png)

## Version 0.1.1.0 (2025-01-13)

* Add an Edit link next to the Sample Script header to make it more obvious that this is a feature.

> ![Sample Script Edit Link](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/sample-script-edit-link.png)

* Clicking on a notification will now open the corresponding job in a new tab in the browser. Previously, clicking on
  notifications had no effect.

* Add a [GVAA Rate Guide](https://globalvoiceacademy.com/gvaa-rate-guide-2/) link next to the Category in the Job
  Highlights. Previously, the GVAA Rate Guide would only be linked from the ad licensing details tags, even though
  there are many categories of jobs that you'd want to look up in the GVAA Rate Guide but that usually just use a
  Non-Broadcast License.
  * Someday I'll make the GVAA Rate Guide links actually link you to the proper section of the Rate Guide again, but
    this has not worked (and has actually been made quite difficult) ever since the last GVAA site redesign, due to the
    very dynamic way that the Rate Guide sections now get loaded in the page.

## Version 0.1.0.0 (2025-01-03)

* For job invitations with VoiceMatch <100%, the VoiceMatch % and any non-matching tags (category, language, voice age,
  accent, role, style) will be highlighted in red. Clicking on them will pop up a dialog box that displays all of your
  demos sorted by how well they match the current job.

> ![Poor VoiceMatch](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/poor-voicematch.png)

> ![VoiceMatch Analysis](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/voicematch-analysis.png)

* On the Job Details page, add a View link next to the Download link for DOCX reference files and sample scripts. These
  will pop up the document in a new tab in your browser so that you don't have to download them and open them in a
  separate application.

> ![View Link for DOCX files](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/view-link-for-docx-files.png)

* Fixed the Firefox version of the extension, which I discovered was egregiously broken (especially the alerts feature)
  ever since I converted from a Tampermonkey script to a full browser extension. Alerts now work on Firefox for Desktop
  and Firefox for Android.

* Also included several changes to guard against errors in individual features from affecting other features on the page,
  like what happened in version 0.0.2.0.

## Version 0.0.2.1 (2024-12-11)

* Fixed bug in Audiobook PFH calculation introduced by previous version.

## Version 0.0.2.0 (2024-12-11)

* Highlight low budgets (<$100) in red. In the future, this threshold will likely be made configurable.

On the Job Details page:

> ![Highlight Low Budget in Job Details](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/highlight-low-budget-in-job-details.png)

On Jobs List pages:

> ![Highlight Low Budget in Jobs List](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/highlight-low-budget-in-jobs-list.png)

* Also, made several minor bug fixes:
  * Handle case where job budget includes cents.
  * Fix parsing of YouTube links in job descriptions in order to catch more cases and to start the video at the proper
    time code when included in the link.
  * Clear alerts icon if you already cleared it in a different window/tab.
  * Fix Client Details sometimes still remaining visible at bottom of page.

## Version 0.0.1.1 (2024-11-21)

Fixed an issue where immediately after logging in you would sometimes see a wall of text starting with:

```
{"status":"success","data":{...
```

This was occurring because the feature that alerts you of new job invitations/listens/shortlists was trying to check for
new data in the background even when not logged in yet. When you log in, Voices.com automatically sends you to the last
page that you had visited. However, if this background check had occurred shortly before you finished logging in,
Voices.com would send you to the special page that loads that data rather than the page that you were actually viewing.

I have fixed the issue by preventing the background script from trying to check for new data unless you are logged in.

Sorry about this issue!

## 2024-11-20

The Voices.com Helper browser extension is now also available on the
[Microsoft Edge Add-Ons site](https://microsoftedge.microsoft.com/addons/detail/voicescom-helper/bekfnbcgjdeapfmnececgjkbhfdenaco).

## 2024-11-12

The Voices.com Helper browser extension (first mentioned in the 2024-10-10 update below) is now publicly released on the
[Chrome Web Store](https://chromewebstore.google.com/detail/voicescom-helper/ehkgogjjjmhlibpmdnpabpocahhbfgni) and the
[Firefox Browser Add-ons site](https://addons.mozilla.org/en-US/firefox/addon/vdc-helper/)! I have also submitted the
extension to the Microsoft Edge Add-ons site, and I will post another update when it has been approved.

## 2024-10-19

* For audiobooks, display the PFH rates under the Budget on the Job Details page and under the Job Budget, Your
Earnings, and Your Quote fields on the Job Response page.

> ![Audiobook PFH in Job Highlights](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/audiobook-pfh-budget.png)

> ![Audiobook PFH in Quote](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/audiobook-pfh-quote.png)

## 2024-10-10

The Voices.com Helper is now a full browser extension! Well, almost. It has been approved for public consumption in the
[Firefox Browser Add-ons](https://addons.mozilla.org/en-US/firefox/) site, so you can now install it on Firefox for
Desktop or Android, but I hear it's going to take at least a couple of weeks for it to be accepted into the
[Google Chrome Web Store](https://chromewebstore.google.com/), so it can't yet be used on Chrome.

The original Tampermonkey script is going to be discontinued, so once the browser extension has been accepted into other
major plugin repositories (for Google Chrome and maybe for Microsoft Edge), I will update the Tampermonkey script to
remove all of its features and instead direct you to remove the Tampermonkey script and install the browser extension.

[Here](https://github.com/jonathankellyva/vdc-helper/wiki/Browser-Extension-Migration) are instructions for removing the
Tampermonkey script and installing the browser extension.

There are also some new features in the first release of the browser extension (which are not present in the
Tampermonkey script, since I will no longer be updating it):

* On the Job Details page, when embedding the audio player for your audition above the Sample Script, also indicate
whether the audition was listened to and/or shortlisted by the client.

> ![Your Audition Client Activity](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/your-audition-with-client-activity.png)

* Send notifications when new job invitations are received and when auditions are listened to or shortlisted by clients.

There is now a new bell icon at the top of all pages, which you can click to see your latest notifications (newest on
top). When there are unread notifications, the bell will be red so that it stands out.

> ![Alerts Menu](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/alerts-menu.png)

Clicking on a notification will navigate to the corresponding job page.

The first time you receive a notification, your browser will prompt you to allow the Voices.com website to pop up
notifications when they arrive, using the native notifications mechanism of your computer. If you don't want to enable
this, you don't need to do so. If you do not enable the notifications, you can still view the notifications by clicking
the bell icon at the top of the page.

_(example desktop notifications on a Mac)_

> ![Desktop Notifications](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/desktop-notifications.png)

Note that you might need to adjust the notification settings for your computer in order for the notifications to
actually pop up on your screen. For example, on a Mac, you might need to visit
<i>System Preferences -> Notifications -> (Your Browser)</i> and enable your browser to display desktop notifications as
either banners or alerts.

## 2024-09-30

* Highlight Live Directed Session tags (i.e., the little bubbles that say "Zoom", "Source Connect", etc.) in gold so
that they stand out. This is done on both the Job Details page and the Job Response page.

_(on Job Details page)_

> ![Live Directed Session](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/lds-tag.png)

_(on Response page)_

> ![Live Directed Session tag on Response Page](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/lds-tag-on-response-page.png)

* The Job Response page also now highlights ads in red/green, just like is already done on the Job Details page. This
helps ads stand out when responding to a job (or editing your response), not just when viewing the job details.

> ![Ads on Response Page](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/ads-on-response-page.png)

* Note: Unfortunately, after a recent redesign of the GVAA Rate Guide page, the GVAA links to individual sections no
longer work. I will try to come up with a solution for this. In the meantime, the links will still take you to the GVAA
Rate Guide, but they just won't scroll down to the proper section automatically.

## 2024-09-29

* When selecting a response template while responding to a job, you will now have the option to check "Automatically use
this template by default", which will cause this response template to filled in by default for all future jobs.

> ![Select Default Template](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/select-default-template.png)

## 2024-09-26

* For jobs you've responded to, add audio controls to play your audition right above the Sample Script. This makes it
much easier to play back your audition while reading the script without having to open both the Job Details and My
Response pages in separate tabs.

> ![Your Audition](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/your-audition.png)

## 2024-09-16

* When editing the Sample Script, it no longer exits editing mode when the text editor loses focus, since this was
causing finicky behavior sometimes. Instead, there is now a Save/Close button that you click. As before (although it was
undocumented), you can still also hold down a modifier key like shift/alt/option/windows/command/ctrl while hitting
Enter to save the script without having to click the Save button. You can also hit Esc to cancel your current edits.

> ![Editing Sample Script](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/editing-sample-script2.png)

* If any audio (mp3/wav), video (mp4), or image (png, jpg, etc.) files are included as reference files on a job listing
page, embed them directly in the page so that you don't have to download them and open them in a separate program.

> ![MP3 Reference File](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/mp3-reference-file.png)
> ![MP4 Reference File](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/mp4-reference-file.png)
> ![PNG Reference File](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/png-reference-file.png)

* Similarly, if the Performance Details includes any YouTube links, embed the video directly in the page.

> ![YouTube Reference](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/youtube-reference.png)

## 2024-09-15

* Make ad licensing durations more concise and readable. (e.g., something like "0 Years: 0 Months: 5 Weeks" now just
displays as "5 weeks".)

> ![More readable Licensing Terms](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/more-readable-licensing-terms.png)

* For certain types of ads (currently Online, Radio, and TV), display a GVAA icon
![GVAA logo](https://raw.githubusercontent.com/jonathankellyva/vdc-helper/refs/heads/main/src/img/gvaa-icon.png) next to the
ad licensing details. Clicking the icon will open the
[GVAA Rate Guide](https://globalvoiceacademy.com/gvaa-rate-guide-2/) a new tab and navigate directly to the
corresponding section for the ad type.

* In the Sample Script header, show the total number of words in the Sample Script. If you select some of the words in
the script, it will also calculate the number of selected words. The calculations also update if you edit the Sample Script.

> ![Sample Script Word Count](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/sample-script-word-count.png)

## 2024-09-11

* Highlight non-perp ads in green so that they stand out just as much as the in-perp ads, which were already being
highlighted red.

> ![Highlight Ads](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/non-perp-ads.png)

* Save Sample Script edits across page loads. If you need to reset back to the original script, you may click the Reset
button.

> ![Editing Sample Script](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/editing-sample-script.png)

## 2024-09-11

* Clicking on the Job Title copies the Job Title to the clipboard. Similarly, clicking the Job ID copies the Job ID to
the clipboard. Finally, holding down one of the shift/alt/option/windows/command/ctrl keys while clicking on either the
Job Title or Job ID will copy both the Job ID and Job Title to the clipboard. (e.g., "12345 - Awesome Job".) This can be
useful when naming a project in your DAW.

> ![Click to copy Job Title/ID](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/copy-job-title.png)

* Abbreviate US states, Canadian provinces, etc., in client location. This just makes it fit a lot more nicely in the
new location at the top of the page, especially on mobile browsers.

> ![Abbreviated Client Location](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/abbreviated-location.png)

* On the Statistics page, show % shortlisted for both submitted and listened auditions. Previously, it only showed the %
of submitted auditions that were shortlisted.

> ![Listen and Shortlist Percentages](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/stat-percentages-new.png)

## 2024-09-06

* Highlight in-perp ads in red so that they stand out.

> ![Highlight In-Perp Ads](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/in-perp-ad.png)

* Hide Performance Details sections that just say "N/A" anyway. No need to take up all of that vertical space!

> ![Hide empty N/A sections](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/hide-empty-sections.png)

* Automatically expand Sample Scripts, rather than always requiring you to click "Read More" on each page load in order
to see more than the first few lines.

* Hide the Managed Services Payment Policy alert at the top of the page for all managed jobs. This alert just takes up a
lot of vertical space at the top of the page. Instead, managed jobs will now just have a Voices.com logo added next to
the Job ID at the top of the page.

> ![Hide Managed Services Payment Policy alert](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/managed-services-payment-policy.png)

> ![Client Details with Managed Services icon](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/client-details-managed-services.png)

* If there are any URLs in the Performance Details section, make them actual links that you can click, rather than
requiring you to copy and paste them. The links will automatically open in a new tab.

> ![Reference Link](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/reference-link.png)
> ![Link in Script](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/link-in-script.png)

* Change the alert box that shows up for flagged jobs to be red instead of blue, so that it seems more like the actual
warning that it is.

> ![Flagged Job](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/flagged-job.png)

* Move the Client Details to a single, compact line at the top of the page under the job title/ID. This is nicer than
having to scroll all the way to the bottom just to see how many reviews the client has, where they're from, etc.

> ![Client Details](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/client-details.png)

## 2024-09-02

* On the Statistics page, allow filtering the Audition History by the Listened/Shortlisted columns by clicking on the
column headers.

> ![Filter auditions by listened](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/filter-auditions-by-listened.png)

> ![Filter auditions by shortlisted](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/filter-auditions-by-shortlisted.png)

## 2024-09-01

* Automatically show listen/shortlist % on Statistics page so that you don't have to calculate them yourself each time
you look at the page.

> ![Listen and Shortlist Percentages](https://raw.githubusercontent.com/wiki/jonathankellyva/vdc-helper/img/stat-percentages-old.png)

## 2024-08-30

* Allow editing Sample Scripts by clicking on them. On Mac, hold Command and click on the script. On Windows, hold the
Windows key and click on the script. On mobile, long press on the script.

* When responding to a job, automatically fill in the bid with the max budget. You can change it if you want to, but why
not automatically fill in with the amount you usually want to use anyway?

* Hide dollar amounts on the Statistics page by default. Click on the dollar amount to show it. This could be helpful
when sharing your screen.

* On the Answered Jobs page and in the Audition History of the Statistics page, link to the job posting rather than your
response. Personally, I usually want to view the job posting rather than my response anyway, so I figured I might as
well link to that by default.
