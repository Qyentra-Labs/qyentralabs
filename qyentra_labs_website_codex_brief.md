# Qyentra Labs --- Website Build Specification for Codex

**Document purpose:** Give Codex a complete implementation brief for
building the official Qyentra Labs website as a polished, responsive,
static website hosted on GitHub Pages.

**Primary goal:** Replace the temporary Google Sites page with a
professional company website that accurately represents Qyentra Labs,
supports organization website verification for Google Play Console, and
remains easy to maintain through GitHub.

------------------------------------------------------------------------

## 1. Project overview

Build a modern, premium, trustworthy website for **Qyentra Labs**, a
technology and software solutions company.

The website should communicate that Qyentra Labs works with businesses,
startups, and entrepreneurs to plan, build, improve, and maintain
digital products and supporting technology systems.

The company offers services across:

-   Mobile application development
-   Web development
-   Backend engineering and API development
-   Cloud solutions and deployment
-   System integration
-   Digital product development
-   Product maintenance and continuous improvement

The site must feel like a credible, established technology company
without making unsupported claims about company size, years in business,
client numbers, awards, certifications, offices, or completed projects.

### Primary outcomes

1.  Present Qyentra Labs professionally to potential clients and
    partners.
2.  Clearly explain the company's services and capabilities.
3.  Provide a working contact route using the official company email.
4.  Work well on desktop, tablet, and mobile.
5.  Be deployable to GitHub Pages without a paid hosting service.
6.  Support Google Search Console HTML-file ownership verification.
7.  Be structured so a custom domain can be connected later without
    rebuilding the site.

------------------------------------------------------------------------

## 2. Brand direction

### Brand name

**Qyentra Labs**

Use the exact spelling and capitalization consistently.

### Tagline

**Building Ideas Into Digital Reality.**

### Supporting statement

> We build innovative digital products and scalable technology solutions
> that help businesses grow.

### Brand personality

-   Modern
-   Premium
-   Clear and confident
-   Technology-focused
-   Professional but approachable
-   International in tone
-   Minimal rather than visually crowded

Avoid: - Generic stock-photo-heavy agency layouts - Excessive animation,
gradients, glow, or glass effects - Fake statistics and fabricated
client testimonials - Unsupported claims such as "industry leader,"
"award-winning," or "trusted by thousands" - Fake office addresses,
phone numbers, social links, or team profiles - Navigation buttons that
do not work

### Logo

Use the Qyentra Labs "Q" mark supplied by the project owner if it is
present in the repository or provided assets.

The mark is a stylized circular **Q** with a diagonal tail and a
blue-to-purple gradient. The wordmark, when shown, reads **Qyentra
Labs**.

If the logo asset is not available: - Do not invent a different brand
mark. - Create a clean text-based wordmark and a simple temporary Q
monogram using CSS or inline SVG. - Keep the logo implementation
replaceable so the supplied official asset can be added later.

Do not place the logo inside the hero background image if it is also
rendered as a separate site logo; avoid duplicate branding.

### Colour palette

Use this as the initial design system:

  Token          Value       Usage
  -------------- ----------- -----------------------------------
  Navy 950       `#101D30`   Hero and dark sections
  Navy 900       `#17243A`   Headings and dark cards
  Navy 800       `#263B56`   Secondary dark surfaces
  Blue           `#2878F0`   Primary accent
  Purple         `#7048E8`   Gradient accent
  Indigo light   `#A5B4FC`   Small highlights on dark surfaces
  Slate 700      `#526176`   Body copy
  Slate 500      `#718096`   Muted text
  Off-white      `#F6F8FC`   Light section backgrounds
  White          `#FFFFFF`   Cards and page surfaces
  Border         `#E5EAF1`   Dividers and card borders

Use the blue-to-purple gradient sparingly, primarily for the logo mark
and small accent details.

### Typography

Prefer **Inter** or a clean system sans-serif stack. If loading a web
font, use a reliable font provider and provide system fallbacks.

Use: - Large, strong hero heading - Clear section headings - Comfortable
body line-height (approximately 1.6--1.8) - Consistent spacing and
restrained font weights

------------------------------------------------------------------------

## 3. Site architecture and navigation

Build a single-page company website with working in-page navigation.

Required sections and anchor IDs:

1.  Home --- `#home`
2.  About --- `#about`
3.  Services --- `#services`
4.  Expertise --- `#expertise`
5.  Contact --- `#contact`

A small footer should follow the contact section.

### Header

Create a responsive header with: - Qyentra Labs logo/wordmark on the
left - Home, About, Services, Expertise links - A Contact link or
button - A mobile menu that opens and closes accessibly

The header should be sticky or fixed only if it does not obscure
content. Add appropriate scroll offset for anchor navigation.

All links must work. Do not use placeholder `href="#"` links.

### Hero section

Use a visually strong hero that follows the reference design already
discussed:

-   Dark navy / slate / teal background
-   Subtle large diagonal geometric shapes
-   Company name label: `QYENTRA LABS`
-   Main headline: `Building Ideas Into Digital Reality.`
-   Supporting copy:
    `We build innovative digital products and scalable technology solutions that help businesses grow.`
-   No unnecessary hero CTA buttons. The owner prefers a clean hero
    without a non-functional Contact Us button.
-   The Qyentra Labs logo may appear in the site header; do not
    duplicate it unnecessarily in the hero.

The hero should be spacious, readable, and responsive. On small screens,
reduce font size and padding without clipping the headline.

### About section

Use a light, editorial layout with a two-column composition on desktop
and a stacked layout on mobile.

Suggested content:

**Eyebrow:** WHO WE ARE

**Heading:** Technology with purpose. Innovation with impact.

**Intro:** \> Qyentra Labs is a technology-driven software development
company focused on creating innovative digital products and delivering
reliable technology solutions that help businesses move forward.

**About copy:** \> We collaborate with businesses, startups, and
entrepreneurs to transform ideas into practical, scalable, and
user-friendly digital experiences. \> \> Our capabilities span mobile
applications, web platforms, backend engineering, cloud solutions, and
system integrations. We bring these disciplines together to deliver
complete solutions from concept and development to deployment and
ongoing support. \> \> We believe great technology should solve real
problems, create meaningful experiences, and support long-term business
growth.

**Side card heading:** What Drives Us

Values: - **Innovation:** Finding better ways to solve problems through
thoughtful technology. - **Quality:** Building dependable solutions with
attention to detail and performance. - **Collaboration:** Working
together with clients and partners to transform ideas into reality. -
**Growth:** Creating scalable products designed for long-term
improvement.

**Vision statement:** \> To build meaningful digital experiences and
technology products that empower businesses, simplify everyday
challenges, and create lasting value.

Do not claim a particular team size or describe the friend/partner as an
employee or co-founder unless the owner later confirms the exact
relationship and preferred wording.

### Services section

Use a light background and six clean service cards. Cards should have
simple inline SVG icons or consistent icon treatment. Avoid emoji as the
primary icon style.

**Eyebrow:** WHAT WE DO

**Heading:** Solutions designed to move businesses forward.

**Intro:** \> From the first idea to a fully developed digital product,
we bring the right expertise and technology together to create solutions
that make a difference.

Services:

1.  **Mobile Solutions** \> Creating intuitive, engaging, and reliable
    mobile experiences that connect businesses with their users.

2.  **Web Development** \> Building modern websites and web platforms
    focused on usability, performance, and growth.

3.  **Backend Engineering** \> Developing robust backend systems, APIs,
    and databases that power digital applications.

4.  **Cloud Solutions** \> Supporting reliable infrastructure,
    deployment, and scalable cloud-based operations.

5.  **System Integration** \> Connecting platforms, services, and
    third-party systems for seamless digital workflows.

6.  **Digital Products** \> Turning concepts into useful digital
    products through planning, engineering, and continuous improvement.

Optional closing line: \> One technology partner. Multiple
possibilities.

### Expertise section

Use a dark navy section to create visual contrast with the light
Services section. Use six capability cards with restrained borders and
blue/purple accents.

**Eyebrow:** OUR EXPERTISE

**Heading:** Engineering ideas into reliable digital experiences.

**Intro:** \> Our strength lies in combining different technical
disciplines to build solutions that are practical, adaptable, and ready
for the future.

Capabilities:

1.  **Product Engineering** \> Transforming concepts into functional
    digital products through thoughtful planning and engineering.

2.  **Application Architecture** \> Designing maintainable and scalable
    foundations that support evolving product requirements.

3.  **Backend & Infrastructure** \> Building dependable server-side
    systems, APIs, databases, and cloud infrastructure.

4.  **User Experience** \> Creating intuitive and accessible experiences
    with a focus on usability and simplicity.

5.  **Integration & Automation** \> Connecting platforms and services to
    simplify workflows and improve operational efficiency.

6.  **Continuous Improvement** \> Enhancing digital products through
    maintenance, optimization, testing, and ongoing support.

Closing line: \> Built for today. Designed for tomorrow.

### Contact section

Use a dark navy gradient section with a clear email contact action.

**Eyebrow:** LET'S CONNECT

**Heading:** Have an idea? Let's build something meaningful.

**Intro:** \> Every great digital product starts with a conversation.
Whether you have a project in mind, need a technology partner, or want
to explore a collaboration, we'd love to hear from you.

**Card heading:** Let's start a conversation.

**Description:** \> Reach out to Qyentra Labs for project discussions,
business inquiries, partnerships, and collaboration opportunities.

**Official contact email:** `qyentralabs@gmail.com`

Create a real `mailto:` link, for example:
`mailto:qyentralabs@gmail.com?subject=Business%20Inquiry%20-%20Qyentra%20Labs`

Do not invent a phone number, postal address, or additional email
address.

### Footer

Keep the footer compact and professional.

Include: - Qyentra Labs wordmark - `Technology & Digital Solutions` -
Copyright year generated dynamically or updated appropriately - Links to
Privacy Policy and Terms only if actual pages are created and contain
meaningful content

Do not include social media icons unless the owner supplies the real
profile URLs.

------------------------------------------------------------------------

## 4. Design and interaction requirements

### Layout

-   Use a consistent max-width content container (approximately
    1120--1200px).
-   Use generous vertical spacing between sections.
-   Alternate light and dark section backgrounds intentionally.
-   Use consistent border radii and card spacing.
-   Avoid overly wide paragraphs; keep readable line lengths.
-   Ensure the hero and each section have clear visual hierarchy.

### Responsive behaviour

Test at minimum: - 360px mobile - 390px mobile - 768px tablet - 1024px
laptop - 1440px desktop

Requirements: - No horizontal scrolling. - No clipped headings or
cards. - Header navigation collapses into an accessible mobile menu. -
Cards become two columns or one column as appropriate. - Images and logo
scale without distortion. - Buttons and links have usable touch
targets. - Hero text remains readable on small screens.

### Interaction

-   Smooth in-page navigation, respecting reduced-motion preferences.
-   Mobile menu opens/closes with keyboard support.
-   Visible hover and focus states.
-   Email link opens the user's mail application.
-   No fake buttons, dead links, or decorative elements that look
    interactive but do nothing.
-   Do not use external JavaScript libraries unless they materially
    improve the result.

### Accessibility

-   Semantic HTML5 landmarks.
-   Correct heading hierarchy.
-   Descriptive alt text for meaningful images.
-   Empty alt text for purely decorative images.
-   Keyboard-accessible navigation and controls.
-   Visible focus indicators.
-   Sufficient text/background contrast.
-   `aria-label` or accessible names for icon-only controls.
-   Respect `prefers-reduced-motion`.

------------------------------------------------------------------------

## 5. Technical implementation

### Preferred approach

Use a lightweight static website: - HTML5 - CSS3 - Vanilla JavaScript
only where needed - No backend - No database - No build step unless
genuinely needed

The site should be easy for the owner to edit and easy for Codex to
maintain.

Do not build the site as separate embedded Google Sites HTML fragments.
Build one coherent website with shared styles and real page-level
navigation.

### Suggested repository structure

``` text
qyentralabs/
├── index.html
├── assets/
│   ├── images/
│   ├── icons/
│   └── logo/
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── googleXXXXXXXX.html
├── robots.txt
├── sitemap.xml
└── README.md
```

The Google verification filename must be the exact filename downloaded
from Google Search Console. The content must remain exactly as Google
supplied it. Do not generate, rename, rewrite, or fabricate the
verification token/file.

If the owner has not yet downloaded the verification file, create a
clearly named placeholder note in the README rather than a fake
verification HTML file. Once the owner provides the file, copy it to the
published site root.

### Code quality

-   Use CSS custom properties for colours, spacing, typography, radii,
    and layout widths.
-   Keep HTML semantic and readable.
-   Keep CSS organized by section.
-   Keep JavaScript minimal and modular.
-   Avoid inline styles except where technically useful.
-   Avoid unnecessary dependencies and frameworks.
-   Ensure there are no console errors.
-   Ensure local links and assets resolve correctly.
-   Add comments only where they help future editing.

------------------------------------------------------------------------

## 6. GitHub Pages deployment

The target is a GitHub Pages project site.

Expected URL format:

`https://<github-username>.github.io/qyentralabs/`

Do not hardcode the username. The repository owner will confirm the
GitHub username.

Deployment requirements:

1.  Repository should be public if using GitHub Free.
2.  Use the `main` branch.
3.  Configure GitHub Pages to deploy from the root of the `main` branch,
    or use a GitHub Actions Pages workflow if necessary.
4.  Ensure `index.html` is at the published root.
5.  Ensure all CSS, JS, image, and navigation paths work from the
    project subpath `/qyentralabs/`.
6.  Avoid root-relative asset paths such as `/css/styles.css` unless the
    site is configured for a root domain. Prefer relative paths such as
    `./css/styles.css`.
7.  Add a README with local preview and deployment instructions.

If using GitHub Actions, use the official GitHub Pages deployment
approach and pin actions to stable versions. Do not add unnecessary
third-party actions.

### GitHub Pages limitations

-   GitHub Pages serves static files; it does not run backend code.
-   Do not put API secrets, private tokens, passwords, or credentials in
    the repository.
-   A public repository means the website source is publicly visible.
-   A custom domain can be configured later if the owner purchases one.

------------------------------------------------------------------------

## 7. Google Search Console HTML verification

The owner intends to verify the GitHub Pages website using Google's
HTML-file verification method.

Implementation requirements:

1.  The owner will download the HTML verification file from Search
    Console.

2.  The owner will provide the exact file to Codex or place it in the
    repository root.

3.  Preserve the exact filename and file contents.

4.  Publish it at the root of the GitHub Pages site.

5.  Confirm that the file is reachable at the exact URL Google expects,
    for example:

    `https://<github-username>.github.io/qyentralabs/googleXXXXXXXX.html`

6.  Open that URL in a browser and confirm it returns the raw
    verification file, not the website homepage or a 404 page.

7.  Only then click **Verify** in Search Console.

8.  Do not delete or rename the verification file after successful
    verification.

Important: Google Search Console verifies ownership of the GitHub Pages
URL. This does not automatically guarantee that Google Play Console will
accept the GitHub Pages URL as the organization's website. Play Console
may require a website association or other verification step. Confirm
the exact Play Console requirement separately before assuming the two
verifications are interchangeable.

------------------------------------------------------------------------

## 8. SEO and trust requirements

Add the following:

-   A meaningful page title,
    e.g. `Qyentra Labs | Technology & Digital Solutions`
-   Meta description summarizing the company's real services.
-   Canonical URL placeholder that can be updated once the final public
    URL is known.
-   Open Graph title, description, and image if a suitable image is
    available.
-   Favicon based on the approved Q mark if supplied.
-   `robots.txt` allowing normal indexing.
-   `sitemap.xml` with the final canonical URL once known.
-   Correct language declaration (`en`).
-   A clear company name and contact email visible in page content.

Do not add fake: - Customer reviews - Client logos - Partner badges -
Awards - Certifications - Office locations - Company registration
numbers - Business statistics - Team biographies

Do not create a Privacy Policy or Terms page with generic legal claims
unless the owner asks for them and supplies the relevant business
practices.

------------------------------------------------------------------------

## 9. Performance and testing checklist

Before marking the task complete, test:

### Functional

-   [ ] All navigation links scroll to the correct sections.
-   [ ] Mobile menu works with mouse, touch, and keyboard.
-   [ ] Contact email link opens correctly.
-   [ ] Logo returns to the Home section.
-   [ ] No dead links or placeholder URLs.
-   [ ] Verification HTML file is served from the site root once
    supplied.

### Responsive

-   [ ] 360px mobile layout works.
-   [ ] 390px mobile layout works.
-   [ ] Tablet layout works.
-   [ ] Desktop layout works.
-   [ ] No horizontal overflow.
-   [ ] No clipped content.

### Quality

-   [ ] No spelling or grammar errors.
-   [ ] No unsupported company claims.
-   [ ] No broken images or missing assets.
-   [ ] No browser console errors.
-   [ ] Reasonable loading performance.
-   [ ] Semantic and accessible markup.
-   [ ] Page title and meta description present.

### Deployment

-   [ ] GitHub Pages is enabled.
-   [ ] `index.html` is published.
-   [ ] Public website URL loads without signing in.
-   [ ] All assets load on the deployed URL.
-   [ ] Search Console verification file is accessible after the owner
    supplies it.
-   [ ] README documents how to update and deploy the site.

------------------------------------------------------------------------

## 10. Codex execution instructions

Work directly in the currently opened repository.

### First inspect

1.  Inspect the existing repository and all supplied assets.
2.  Identify whether the official Qyentra Labs logo and hero artwork are
    available.
3.  Preserve any valid Google verification file already present.
4.  Do not overwrite or delete user-provided assets without checking
    their purpose.

### Then implement

1.  Build the complete website described in this specification.
2.  Use the supplied logo if available.
3.  Create a consistent visual system across all sections.
4.  Make all navigation functional.
5.  Make the layout responsive and accessible.
6.  Add SEO metadata and deployment documentation.
7.  Configure GitHub Pages deployment only if repository permissions and
    project setup allow it.
8.  Do not invent the Google verification file.

### Before finishing

Run the available local checks. If a browser preview or screenshot tool
is available, inspect desktop and mobile layouts and fix visible issues.

Provide the owner with: - A short summary of what was built. - The files
created or changed. - Any assets or information still required from the
owner. - Exact GitHub Pages setup steps if deployment could not be
completed automatically. - The final public URL once deployment is
confirmed. - The exact URL to test the Google verification HTML file
once the owner supplies it.

**Do not claim the site is live, verified, or approved unless the
corresponding action has actually succeeded.**

------------------------------------------------------------------------

## 11. Owner-provided details and placeholders

Use only these currently confirmed details:

  ----------------------------------------------------------------------------------
  Field                               Value
  ----------------------------------- ----------------------------------------------
  Company name                        Qyentra Labs

  Tagline                             Building Ideas Into Digital Reality.

  Company email                       qyentralabs@gmail.com

  Website direction                   Modern, premium, international technology
                                      company

  Hosting preference                  GitHub Pages

  Source control                      GitHub

  Initial domain                      GitHub Pages URL

  Existing temporary site             `https://sites.google.com/view/qyentralabs/`
  ----------------------------------------------------------------------------------

Still to be supplied or confirmed:

-   GitHub username / repository URL
-   Official logo file (if not already in repository)
-   Google Search Console HTML verification file
-   Whether the Google Sites URL should redirect to or be retired after
    the GitHub Pages site is live
-   Any official business address or phone number, only if the owner
    wants these published

------------------------------------------------------------------------

## Final direction

The result should look like a thoughtfully designed technology company
website---not a generic template, not a collection of disconnected embed
cards, and not a personal developer portfolio.

Prioritize a strong brand identity, clear service descriptions,
trustworthy company information, polished responsive layouts, and
maintainable code.

Build the complete website now, using sensible design decisions where
details are not specified. Ask the owner only when a real credential,
official asset, or factual business detail is required.
