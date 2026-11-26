# DNS Resolver

English · [Español](README.es.md)

DNS Resolver is a Linux desktop app for inspecting DNS records. Choose a DNS server, network interface, and record types, then run a lookup over UDP, TCP, or DNS over HTTPS (DoH). Read the answers in a table, copy a syntax-highlighted JSON block, or copy a Markdown table into an issue or report.

![DNS answers for drawcoders.com in the Midnight Orchid theme, with record types and network settings on the right](caps/cap-theme-mindnight.png)

## Download and run

This repository hosts binary releases and tracks bugs and feature requests. Download the Linux x64 build from the **Assets** section of a [GitHub release](../../releases).

For the Linux bundle, extract the entire archive. Keep `dns_resolver`, `lib/`, and `data/` together. From the directory containing the executable, run:

```sh
./dns_resolver
```

You can run the release without installing the Flutter SDK.

## Run a lookup

1. Enter a hostname, such as `example.org`.
2. Open the **NS Server** menu to choose a resolver, or add your own under **Custom**. Check the outgoing network interface. For a loopback resolver such as `127.0.0.53`, select the loopback interface.
3. Choose the record types and press **Enter** or click the play button. While the lookup runs, the same button lets you stop it.
4. Use the icons in the results header to switch between the table, JSON, and Markdown. In the Markdown view, scroll horizontally to read long rows or select and copy the full report.

![DNS server picker alongside the results table](caps/dns-servers.png)

![Markdown report in the Amber theme, with aligned columns and a list of queried record types](caps/cap-theme-amber.png)

## Bugs and feature requests

Check the [existing issues](../../issues) first. To report a bug, include the app version, Linux distribution, steps to reproduce, and what you expected to see. For a lookup problem, include the protocol and record type if relevant. Use **Reportar un error** for bugs or **Propuesta de nuevas ideas** for suggestions in the [issue form chooser](../../issues/new/choose).
