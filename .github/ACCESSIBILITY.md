# Accessibility

I want everyone preparing for SC-500 to be able to read and get around these notes, including people who use a
keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This
statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me
about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of
> conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not
> audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to content**
  link comes first on every page. The navigation drawer moves focus inside when it opens and back to the menu button
  when it closes, and **Esc** closes both the drawer and search. The floating **Home** and **Back to top** buttons
  appear whenever they receive focus, even before you've scrolled. Wide tables and diagrams that scroll sideways on
  narrow screens can take keyboard focus, so you can scroll them with the arrow keys.
- **Search:** open it with **Ctrl+K** (**Cmd+K** on a Mac) or **/**. It uses a native dialog, the number of results is
  announced as you type, and the arrow keys move through the results while focus stays in the search box.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and
  footer. The sidebar, the **On this page** outline, the previous/next links and the floating **Home** and **Back to
  top** buttons sit in labelled landmarks, the sidebar marks the page you're on, and icon-only buttons have text labels.
  When the sidebar is folded to an icon rail, its links keep their names for screen readers. Headings follow in order
  without skipping levels.
- **Images and diagrams:** every image has alt text, or an empty one if it's only decoration. Each diagram sits in a
  figure with a caption that sums up what it shows, and a screen reader announces that caption as the diagram's name. If
  JavaScript is off, you see the diagram's text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting, search highlights and the home page banner, meets the
  WCAG AA contrast ratio of 4.5:1 (3:1 for large text) in both the light and dark themes. Links in running text are
  underlined, and callouts use an emoji as well as a colour, so colour is never the only signal. The site follows your
  operating system's light or dark setting until you choose one.
- **Motion:** if your device asks for reduced motion, animations and smooth scrolling are turned off.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page
  scrolling sideways. On a wide screen the sidebar can fold to an icon rail, and on a narrow one it becomes a drawer.
  **On this page** folds into a card under the page title.
- **Print:** printing leaves out the header, the navigation, the footer and the floating buttons.

## 🔍 Latest Check

**December 2, 2026.** I checked all eight pages in both themes with [axe-core](https://github.com/dequelabs/axe-core)
4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280
pixels) and at 320 pixels, loading each page fresh in each theme. I ran it on the search dialog with results showing and
on the open navigation drawer too. Axe can't measure text that sits on a gradient, so I measured that text separately,
including the home page banner, the sidebar badges and the diagram labels. By hand, I also checked keyboard order and
focus, reflow, heading levels, alt text, and how diagrams and tables are marked up.

The first pass found these WCAG failures:

- **Contrast (1.4.3):** warning callout titles, the sidebar badges, the current page's label in the sidebar and on the
  Skill 3 page, the footer's Maintainer badge, a table pill, some code highlighting, the amber table headers on the
  Exam tips page, text on the home page banner, search highlights and, in the dark theme, the numbers in numbered steps
- **Use of colour (1.4.1):** links in running text stood out by colour alone
- **Keyboard (2.1.1):** tables and diagrams that scroll sideways on narrow screens couldn't take keyboard focus
- **Name, role and value (4.1.2):** each search result put a link inside a list option
- **Label in name (2.5.3):** the search close button showed "Esc" but was named "Close search"
- **Focus visible (2.4.7):** the search box had no focus indicator, and **Back to top** could take focus while hidden

It also found best-practice issues: footer headings that skipped levels, a floating button outside any landmark, empty
table header cells and diagrams with no accessible name. All of them were fixed, and a re-check of the same pages,
themes and widths found no violations.

A follow-up the same day folded the sidebar to its icon rail, which the first pass hadn't tried. Folding hid each link's
label from screen readers as well as from view, so every sidebar link was left without a name (**Link purpose, 2.4.4**,
and **Name, role and value, 4.1.2**). The label is now hidden only visually, and a re-check of every page in both
themes, with the rail folded as well as at the earlier widths, found no violations.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop
and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology,
treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked
  through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the
  next manual check.
- **Diagrams are drawn as SVG graphics.** A screen reader gets each diagram's name from its caption, plus the
  explanation in the text around it, but it may not be able to follow the diagram's structure box by box.
- **Wide tables and diagrams scroll sideways** on narrow screens rather than shrinking the text. You can scroll them
  with the keyboard, but it can still be awkward with a screen magnifier.
- **Printing from the dark theme** keeps the dark theme's light text colours, so switch to the light theme before you
  print.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please
[open an issue](https://github.com/marcogrimaldi29/sc-500-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose
**Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub,
send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with
**"Accessibility: SC-500 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content
suggestions. I maintain the site on my own, so fixes are best effort, as the
[contributing guide](https://github.com/marcogrimaldi29/sc-500-study-notes/blob/main/.github/CONTRIBUTING.md) explains.
If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 2, 2026.*
