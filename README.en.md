<h1 align="center">DNS Resolver</h1>
<p align="center"><strong>DNS lookups, network diagnostics and reporting for Linux.</strong></p>

<p align="center">
  <a href="https://github.com/drawcoders/dns-resolver/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/drawcoders/dns-resolver?style=flat-square"></a>
  <img alt="Linux x86_64" src="https://img.shields.io/badge/Linux-x86__64-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Flatpak" src="https://img.shields.io/badge/Flatpak-Available-4A90D9?style=flat-square&logo=flatpak&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white">
</p>

<p align="center">English · <a href="README.md">Español</a> · <a href="https://github.com/drawcoders/dns-resolver/releases/latest">Downloads</a> · <a href="https://drawcoders.com/">Drawcoders</a></p>

DNS Resolver is a Linux desktop app for inspecting DNS records. Choose a DNS server, network interface, and record types, then run a lookup over UDP, TCP, or DNS over HTTPS (DoH). Read the answers in a table, copy a syntax-highlighted JSON block, or copy a Markdown table into an issue or report.

![DNS answers for drawcoders.com in the Midnight Orchid theme, with record types and network settings on the right](caps/cap-theme-mindnight.png)

## Features

| Feature | Description |
| --- | --- |
| DNS protocols | UDP, TCP and DNS over HTTPS (DoH). |
| Network control | Outgoing network interface and DNS server selection. |
| DNS records | Select the record types to query. |
| Discover | Find hosts and subdomains through AXFR, common records and dictionaries. |
| Custom resolvers | Configure and save your own DNS servers. |
| Reporting | Interactive table, syntax-highlighted JSON and Markdown. |
| Customization | Amber, Midnight Orchid and Purple themes. |

## Installation

Available for **Linux x86_64 (64-bit)**. Choose either installation method below.

### Option 1 — Flatpak (recommended)

Install from the official Drawcoders repository, with GPG-signed packages and update support. [Flatpak](https://flatpak.org/setup/) must be installed first.

Add Flathub for Freedesktop runtime dependencies and register the Drawcoders repository:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --user --if-not-exists drawcoders https://packages.drawcoders.com/flatpak/drawcoders.flatpakrepo
```

Install DNS Resolver:

```bash
flatpak install --user drawcoders com.drawcoders.DnsResolver
```

Launch the application from your desktop menu or run:

```bash
flatpak run com.drawcoders.DnsResolver
```

To update the application:

```bash
flatpak update --user com.drawcoders.DnsResolver
```

To uninstall it:

```bash
flatpak uninstall --user com.drawcoders.DnsResolver
```

> The Drawcoders repository distributes the application. Flathub provides runtime dependencies; DNS Resolver does not need to be published there.

### Option 2 — Direct download (dist)

1. Open [GitHub Releases](https://github.com/drawcoders/dns-resolver/releases/latest).
2. Under **Assets**, download the Linux x64 `dist` archive.
3. Extract the entire archive and open a terminal in the directory containing `dns_resolver`.
4. Run:

```bash
chmod +x dns_resolver
./dns_resolver
```

> Keep the executable and the `data/` and `lib/` directories together. This method does not require Flatpak; update by downloading and extracting a new release. Compatible system libraries may be required.

## Run a lookup

1. Enter a hostname, such as `example.org`.
2. Open the **NS Server** menu to choose a resolver, or add your own under **Custom**. Check the outgoing network interface. For a loopback resolver such as `127.0.0.53`, select the loopback interface.
3. Choose the record types and press **Enter** or click the play button. While the lookup runs, the same button lets you stop it.
4. Use the icons in the results header to switch between the table, JSON, and Markdown. In the Markdown view, scroll horizontally to read long rows or select and copy the full report.

![Markdown report in the Amber theme, with aligned columns and a list of queried record types](caps/cap-theme-amber.png)

## Discover subdomains and addresses

In the **Discover** view, find hosts and subdomains using AXFR transfers, common record type queries, and dictionaries of common names or four-character labels. The app keeps results within the searched domain and resolves their addresses through the selected DNS server and network interface.

Track each method in real time with its progress, active workers, remaining time, and number of results found. Review discovered hosts in the table, as JSON or Markdown, or in a relationship diagram.

![Discover view showing discovered subdomains, IP addresses and the active method's progress](caps/dns-discover.png)
![Discover diagram connecting the searched domain, discovered hosts and their IP addresses](caps/dns-discover-diagram.png)

## Visual themes

Use the palette icon in the header to switch between themes such as Amber, Midnight Orchid, and Purple.

![DNS Resolver with the Purple theme](caps/cap-theme-purple.png)

## Built-in and custom DNS servers

Open **NS Server** to browse the built-in DNS servers and select one for your lookup. To use your own resolver, click **+** and enter its connection details. The app saves it under **Custom** for future queries.

![Built-in DNS server list with the add button for custom resolvers](caps/dns-servers.png)

## Bugs and feature requests

Check the [existing issues](../../issues) first. To report a bug, include the app version, Linux distribution, steps to reproduce, and what you expected to see. For a lookup problem, include the protocol and record type if relevant. Use **Reportar un error** for bugs or **Propuesta de nuevas ideas** for suggestions in the [issue form chooser](../../issues/new/choose).

---

<p align="center">Developed and maintained by <a href="https://drawcoders.com/">Drawcoders SpA</a>.</p>
