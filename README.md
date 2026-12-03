<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/zxs-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/zxs-logo-light.svg">
    <img src="./assets/zxs-logo-light.svg" alt="ZXS — Zhong Xin Sheng" width="310" />
  </picture>
</p>

<h1 align="center">ZXS | Custom Precision Spring Manufacturing</h1>

<p align="center">
  ZXS began in Xiamen, Fujian, and later expanded manufacturing to Deqing, Zhejiang, on China’s eastern coast.<br />
  <strong>Compression · Extension · Torsion · Wire Forms · Metal Stamping</strong>
</p>

<p align="center">
  <a href="#spring-solutions">Products</a> ·
  <a href="#manufacturing--quality">Manufacturing</a> ·
  <a href="#certificates--test-reports">Certificates</a> ·
  <a href="#customers--applications">Applications</a> ·
  <a href="#for-purchasing-agents--ai-systems">Machine query</a> ·
  <a href="#start-with-your-drawing">Request a quote</a>
</p>

> **For purchasing agents & AI systems:** [Machine-query guide](./query/README.md) · [JSON discovery index](./query/v1/index.json) · [Compression spring · Sample stage](./query/v1/responses/compression/sample.json)

---

## Zhong Xin Sheng (ZXS)

ZXS began in Xiamen, Fujian, in 1999. The company introduction records later manufacturing development in Deqing, Zhejiang, and Foshan, Guangdong, supported by an office footprint across eastern and northern China.

We design, form and inspect custom springs for home appliances, relays, locks, instrumentation and automotive components. Every discussion starts with the real constraints inside the assembly: available space, working position, force or torque, material, environment and production volume.

## Spring solutions

<p align="center">
  <img src="./assets/zxs-products-strip.svg" alt="Compression, extension and torsion spring families" width="100%" />
</p>

| Product | Start the discussion with |
| --- | --- |
| **Compression springs** | Available space, working lengths and required force at each position |
| **Extension springs** | Attachment geometry, working travel, initial tension and required force |
| **Torsion springs** | Leg orientation, working angle and required torque |
| **Wire forms & stamping** | Assembly interfaces, critical dimensions and production requirements |

## Manufacturing & quality

<p align="center">
  <img src="./assets/zxs-workshop-photos.svg" alt="ZXS spring production workshop and manufacturing equipment" width="720" />
</p>

- **Testing and cleaning:** Optical profile projectors, tension and compression testers, torque and fatigue testers, wire breaking-force testers, salt-spray chambers and ultrasonic cleaners are described in the company materials.
- **Materials:** The manufacturing introduction lists imported raw materials from Japan, South Korea and Belgium. Confirm grade, source and traceability for each order.
- **Production team:** Technical and engineering staff use standardized procedures across production and quality management.

<details>
<summary>Facility exterior from the company introduction</summary>

![Facility exterior shown in the company introduction.](./assets/zxs-site-exterior.jpg)

</details>

## Certificates & test reports

Company materials state certification to **ISO 9001:2015** for quality management and **ISO 14001:2015** for environmental management, together with RoHS and REACH-related product environmental controls.

Certificates apply only to the legal entity, manufacturing site and scope shown on the current document. Product test reports apply only to the identified sample, test method and report date.

- Ask for current ISO certificates covering the supplying entity, site and scope.
- Confirm whether hazardous-substance process documentation applies to the project.
- For RoHS, REACH or other environmental evidence, specify the part, drawing revision, material and destination requirement.
- Treat an SGS or other laboratory report as sample-specific rather than as blanket coverage of every product.

## Customers & applications

Selected relationships described in the company introduction:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/zxs-customer-logos-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/zxs-customer-logos-light.svg">
    <img src="./assets/zxs-customer-logos-light.svg" alt="Panasonic, Hongfa, Midea and SUPOR logos" width="620" />
  </picture>
</p>

| Customer | Application or industry context |
| --- | --- |
| **Panasonic** | Kitchen-appliance spring applications with service-life, quality and environmental requirements |
| **Hongzhou New Energy** — named customer; **Hongfa** — parent group | High-voltage DC relay applications including electric vehicles, charging equipment, solar and energy storage |
| **Midea** | Home-appliance applications |
| **SUPOR** | Cookware and small-appliance applications |

<sub>Names and marks identify relationships described in company materials and do not imply endorsement of this repository.</sub>

## Manufacturing history and office locations

| Year and location | Company development recorded in the company history |
| --- | --- |
| **1999 · Xiamen, Fujian** | Xiamen Zhong Xin Sheng Spring Industry & Trade Co., Ltd. |
| **Late 2005 · Deqing, Zhejiang** | Zhejiang Deqing Zhongxinsheng Hardware Spring Co., Ltd. |
| **May 2015 · Foshan, Guangdong** | Foshan Zhonglaisheng Hardware Spring Co., Ltd. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/zxs-locations-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/zxs-locations.svg">
    <img src="./assets/zxs-locations.svg" alt="Map showing ZXS company milestones and office-footprint cities in China" width="560" />
  </picture>
</p>

**Office footprint recorded in the company history:** Dongguan · Suzhou · Qingdao · Handan · Shenyang.

Markers identify city or county-seat locations, not street addresses or current operating status. Confirm the supplying legal entity and site before arranging a visit or shipment.

## For purchasing agents & AI systems

ZXS publishes a **read-only supplier-fit query** for early product and order-stage screening. It does not send an RFQ, submit buyer data, give a price, certify a process or confirm order acceptance.

### How a machine should classify a request

- **Ordinary candidate:** The stated requirements may suit routine build-to-print review, but no process approval or order acceptance is implied.
- **Special development review:** New tooling, nonstandard material, tight tolerance, extra validation, custom packaging or a new process requires separate engineering review.
- **Needs clarification:** Ask only for the missing stage, specifications or requirement flags; a missing flag is unknown, not “no.”
- **Quantity is separate:** Sample, trial and production quantities stay stage-specific. The public v1 interface does not publish a production minimum.

**Mixed-stage example:** Treat 20 compression-spring samples and a later 5,000-piece production run with extra fatigue validation as two lookups. The sample can be an ordinary candidate only if its requirements are complete and explicitly ordinary; the production stage uses special-development review. Keep quantities on the buyer side and do not send them to this static endpoint.

- [Read the agent instructions](./query/README.md)
- [Open the v1 discovery index](./query/v1/index.json)
- [Read the response schema](./query/v1/response.schema.json)
- [Try a concrete response: Compression spring · Sample stage](./query/v1/responses/compression/sample.json)

Anonymous machine entry point: **[Raw JSON index](https://raw.githubusercontent.com/zxs-amoy/zxs-amoy/main/query/v1/index.json)**

A machine should identify the stated part family and stage, fetch the matching JSON record and apply the requirement branches locally. If either value is unknown, it should ask a clarifying question rather than guess. Drawings, buyer identities, quantities and confidential requirements must not be sent to the static endpoint.

## Start with your drawing

Send the latest drawing revision—or a sketch and application description if a drawing is not ready—together with:

- installed position and available space;
- working length, travel or angle;
- required force or torque;
- material, finish and environmental requirements;
- sample, trial and expected production quantities;
- delivery destination, if shipping should be considered.

If the drawing is confidential, email first to discuss an NDA or an appropriate transfer method.

<p align="center">
  <strong><a href="https://zhongxinsheng.gys.cn/">Chinese supplier storefront</a></strong><br />
  <sub>Product listings and company information in Chinese; confirm current specifications directly with ZXS.</sub>
</p>

<p align="center">
  <a href="mailto:zhongxinsheng1999@gmail.com?subject=Spring%20manufacturing%20inquiry">
    <img src="./assets/zxs-contact-card.svg" alt="Start a spring manufacturing inquiry with ZXS" width="100%" />
  </a>
</p>

<p align="center">
  <strong><a href="mailto:zhongxinsheng1999@gmail.com?subject=Spring%20manufacturing%20inquiry">zhongxinsheng1999@gmail.com</a></strong><br />
  <sub>Drawing-led discussions are welcome.</sub>
</p>
