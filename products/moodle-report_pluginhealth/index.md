---
title: Plugin health
category: Reports
parent: "Reports"
nav_order: 20
permalink: /products/moodle-report_pluginhealth/
---

# Plugin health

Plugin health helps Moodle administrators plan upgrades by combining installed plugin declarations with public release metadata from Moodle's official plugin information service. It shows likely upgrade actions for third-party plugins without downloading, installing, or changing them.

The report uses compatibility information from installed plugins and Moodle Marketplace. Test plugins together on a copy of the site before upgrading a live site.

## Key features

- Inventory installed third-party plugins using Moodle's plugin manager.
- Compare the exact installed release and the best available release with a selected Moodle target.
- Distinguish **Ready**, **Update required**, **Blocked**, **Manual review**, and **Unknown** results, with accessible explanations, supporting evidence, and concise recommendations.
- Show local code and database state, requirements, dependencies, and reverse dependencies.
- Add short-lived, cached aggregate usage counts for installed contributed activities, blocks, question types, course formats, and enrolment methods.
- Load external results progressively and cache responses to reduce repeat requests.
- Export complete CSV and JSON action registers for upgrade planning.
- Handle custom plugins, missing listings, paid listings, rate limits, and external-service outages without treating missing information as proof of incompatibility.

## Screenshots

These screenshots show Plugin health 1.3.0 on a populated Moodle 5.1 demonstration site using the Pukunui Aurora theme in light mode. The report checks a Moodle 5.3 target. No personal records are shown; course content on the demonstration site is fictional demonstration data.

### Upgrade-readiness report

![Plugin health 1.3.0 checking Moodle 5.3, with readiness totals and four blocks filtered to Update required](images/plugin-health-report.jpg)

*A completed analysis of 40 additional plugins, filtered to show blocks that require an update. Readiness totals cover the whole inventory; the table shows the selected subset. Results use real release metadata and are planning guidance, not a guarantee of runtime compatibility.*

### Plugin details and evidence

![Expanded Completed courses details showing the installed build, installation status, compatible release, declared requirements, and Moodle 5.3 compatibility evidence](images/plugin-health-details.jpg)

*Details explain why an update is recommended and distinguish a correct installation from compatibility with the target Moodle version. Public source, documentation and issue links support further review.*

### Administrator About tab

![Plugin health About tab showing installed release, supported Moodle versions, maintainer information, and support links](images/plugin-health-about.jpg)

*The About tab shows installed release 1.3.0, the supported Moodle 4.5–5.3 range, licence, maintainer information, and documentation and support links. Values come from installed plugin metadata.*

## Requirements

- Plugin health 1.3.0 (build 2026121600) supports Moodle 4.5 LTS through 5.3. A site running 4.5 can assess a move to 5.3 before upgrading.
- Release 1.2.0 (build 2026112401) requires Moodle 5.1 and supports 5.1–5.3.
- PHP and database versions supported by the selected Moodle release.
- Outbound HTTPS access to `download.moodle.org` for external release metadata.
- No additional Moodle plugin, service account, API credential, or paid service is required.

Check the requirements of the package you install. The target list can include later Moodle branches for planning. Finding a newer target does not extend the supported installation range.

## Installation

Get the Plugin health ZIP from [Plugin health on Moodle Marketplace](https://marketplace.moodle.com/plugins/report_pluginhealth). On the Versions tab, check the release, build number and supported Moodle versions before downloading. Open **Site administration > Plugins > Install plugins**, upload the ZIP, complete validation, and follow the displayed upgrade steps.

No separate dependency installation or command-line setup is required. The report does not create its own database tables or scheduled tasks.

## Configuration and use

### Analyse installed plugins

Open **Site administration > Reports > Plugin health**. In 1.3.0, the report shows the current Moodle version and plugin count. Select a target and choose **Check compatibility**. Earlier versions use **Analyse plugin health**.

The running branch uses the installed build. For upgrades the report uses the highest stable build it knows for each branch. Moodle 5.3 is the default on supported sites. A newer branch appears when Moodle’s own cached core update information includes a stable release. The report does not request a core update check. If checks are disabled or data is unavailable, the bundled release baselines remain available. Check the build source and date before drawing conclusions about point releases.

### Work through the results

1. Select a readiness total to filter the list. Select it again to clear it. Use **Show only plugins requiring attention** to hide ready results.
2. Search by name or component. **More filters** includes enabled state, listing, dependencies, measurable usage and local evidence. **Reset filters** restores the complete inventory.
3. Sort by plugin, readiness or usage. **Details** shows builds, local installation state, declared requirements, dependencies, evidence and available public links. **Installed correctly** means the installed code and database agree. An upgrade may still require a newer release.
4. Start with shared dependencies in **Recommended upgrade actions**. Follow the links to the relevant entries. Test any changes on a copy of the site, then run the assessment again. A proposed dependency update does not prove every dependent plugin will work.
5. Review high usage entries. The indicator starts at 1,000 recorded instances. Counts have different units by plugin type and do not measure criticality. **Not measured** means the plugin type has no aggregate counter. A measured zero means no matching instances were found.

### Interpret results

- **Ready:** the installed code or exact release declares support for the target, and no local dependency blocker was found. This is not runtime certification.
- **Update required:** the installed release needs attention and a newer stable release declares target support.
- **Blocked:** the installation or a dependency is broken, or an explicit requirement prevents the upgrade without a verified replacement.
- **Manual review:** declarations conflict or coverage is incomplete. A support range ending on an earlier branch alone does not prove incompatibility.
- **Unknown:** remote metadata is unavailable and local declarations are inconclusive.

A custom or unlisted plugin can be **Ready** when its installed declarations explicitly support the target. The report marks that evidence as local-only. Aggregate usage counts help prioritise review but do not establish how important a plugin is to a particular course or organisation.

### Export an action register

Open **Download report** and choose **Download CSV** for a spreadsheet or **Download JSON** for structured data. Both formats include all plugins regardless of filters, the target build and its source, and any dependencies requiring investigation. If the evidence has changed since the check, reload and rerun it before downloading. These exports contain plugin metadata and aggregate impact counts, not personal records or package download URLs. Treat the export as a planning snapshot and repeat the analysis after changing installed plugins.

### View plugin information

Open **Site administration > Reports > Plugin health > About** for the installed release, supported Moodle range, licence, maintainer websites, and documentation and support links. It is informational only; Plugin health has no configurable settings or Plugins-page settings link.

## Privacy and permissions

The report, About tab, and exports require the system capability `report/pluginhealth:view`, granted to managers by default. Learners and other users without the report capability cannot access them.

Plugin health reads aggregate usage counts through Moodle's database API and retains them briefly alongside public plugin metadata in Moodle's cache. It does not store, display, export, or send individual user records to the external metadata service. Its Privacy API provider declares the external technical metadata transfer and handles privacy requests without exporting or deleting shared technical caches, because those caches are not associated with individual users.

External requests send plugin component names, installed version numbers, and the selected Moodle target to Moodle's public metadata service. Moodle's configured proxy is respected, TLS certificates are verified, and responses are cached. No credentials are required. If the service is unavailable, local evidence remains available and inconclusive results are reported explicitly.

The plugin does not purchase, download, install, or update Marketplace packages. Paid and free listings are used only as metadata.

## Troubleshooting

- If a batch stops, **Retry check** continues from the last completed batch. If the inventory or build changed, reload and recheck.
- For a missing future target, review Moodle’s own update information and check that a stable release is available. The report works with locally cached data and cannot discover every branch offline.

- If the report is unavailable, check the user's system-level `report/pluginhealth:view` capability.
- If a plugin is **Unknown**, verify outbound HTTPS access and Moodle proxy settings, then retry after the temporary failure cache expires.
- If a custom plugin requires **Manual review**, check its installed version declarations and ask its maintainer for target-version support evidence.
- If a plugin is **Blocked**, inspect its local code/database state and dependency details before choosing an upgrade action.
- If declarations conflict, do not treat a Marketplace listing alone as proof that the installed code is compatible.
- Successful and missing-listing responses are cached for up to one day; temporary failures are cached for five minutes. A site administrator can purge Moodle caches when an immediate refresh is necessary.
- If exports or analysis appear incomplete, reload the report and repeat the analysis; the plugin makes no installation changes that need to be rolled back.
- If the report layout appears unstyled after an upgrade, purge Moodle caches so the current plugin stylesheet is served.

## Support and licence

- [Report a Plugin health product issue](https://github.com/PukunuiMalaysia/moodle-docs/issues/new?template=product-bug.yml)
- [Request a Plugin health feature](https://github.com/PukunuiMalaysia/moodle-docs/issues/new?template=feature.yml)
- [Report a documentation issue](https://github.com/PukunuiMalaysia/moodle-docs/issues/new?template=documentation.yml)
- [Pukunui Malaysia support](https://pukunui.com/location/malaysia/)
- [Email Pukunui Malaysia](mailto:hello.my@pukunui.com)

Plugin health is licensed under the [GNU General Public License v3 or later](https://www.gnu.org/licenses/gpl-3.0.html). This documentation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
