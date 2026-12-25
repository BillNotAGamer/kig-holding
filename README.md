# KIG Holding

KIG Holding is a corporate and hospitality platform that connects brand discovery with practical dining decisions. Guests can browse menus, find branches, and send reservation requests. The same application gives staff a workspace for maintaining venue information, publishing content, reviewing inquiries, and managing reservation policies.

![KIG Holding corporate and multi-brand hospitality platform combining a featured restaurant brand view, guest reservation request form, and staff branch-policy calendar](assets/readme/kig-platform-hero.webp)

_KIG Holding platform overview compiled from cleared BILLY Museum hospitality-platform case-study excerpts (Vietnamese UI): featured restaurant brand `Truyền Thuyết Champong` (left), alongside fictional guest reservation intake and staff policy-calendar demonstrations (right). No employee portraits are shown._

## A shared platform for distinct venues

Corporate pages introduce the organization and its hospitality concepts. Guests can move from that overview to menu groups and branch listings, then request a table for a specific venue, date, and party size. Contact and franchise inquiries have a separate intake path. Staff can maintain the material guests see and review the requests those pages generate.

![Detailed side-by-side view of KIG Holding's guest reservation request form and staff branch-policy calendar with fictional data](assets/readme/kig-menu-reservation.webp)

_Closer view of the isolated demonstration workflow (Vietnamese UI, fictional branch `Chi nhánh Mẫu · Phố Mây` and fictional records): submitting records a pending request subject to branch-policy evaluation and staff review, not an instant confirmed reservation._

## Engineering the hospitality workflow

### Separate venue information from menu publishing

Guests need current location information and readable menus, while staff need to manage them on different schedules. The application models branches separately from menu groups. A menu group holds ordered page images, and public queries return published groups and pages. Branch queries select active venues and provide a separate list for reservations. Staff can change menu pages and branch availability through their respective workflows.

### Use the same branch policy at preview and submission

Reservation rules can vary by date, branch, and party size. The public policy check and the reservation service use the same policy evaluator, which combines blocked dates, branch overrides, and default minimum-party requirements. When saving a request, the service rechecks the policy inside a database transaction coordinated with policy updates. The saved request starts in a pending state for staff review. The public check reports whether the request meets the configured rules.

### Protect staff edits from stale policy changes

Two staff members can open the same policy date before either saves. A branch policy is stored by branch and date, and updates carry an expected record version. The service detects stale writes and reports a conflict, giving staff a chance to reload the current rule before changing it.

### Keep content editing independent of image storage

Menu pages and editorial items reference images that can outlive a storage configuration change. Admin controllers delegate uploads and deletions to an image storage service. It selects the configured provider for new uploads and resolves deletions against the stored reference. The application can maintain older image references while using a different provider for new media.

## System architecture

ASP.NET Core MVC serves the public Razor pages and the authenticated staff area. Controllers send reservation, menu, branch, and contact work to domain services. Entity Framework Core maps the application’s records to PostgreSQL. An image storage service handles media separately from the relational records.

## Delivery evidence

KIG Holding has been delivered to production, as confirmed by the product owner. The [reviewed source](https://github.com/BillNotAGamer/kig-holding/commit/8dc1f22bd8a9671b88ced823800f2f3ecfb6e635) supports the implementation described here. The portfolio case study shows the public presentation and separately labeled local demonstrations. Current production workflows and deployment revision parity remain unverified.

## Design and engineering

Billy Tran, Digital Product Engineer, directed the product and engineering work. AI-assisted tools supported research, implementation, testing, and iteration.

[Read the KIG Holding portfolio case study](https://billytran-portfolio.netlify.app/en/work/hospitality-platform)
