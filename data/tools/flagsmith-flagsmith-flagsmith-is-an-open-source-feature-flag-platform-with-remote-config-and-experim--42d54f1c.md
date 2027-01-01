---
title: "Flagsmith/flagsmith: Flagsmith is an open-source feature flag platform with remote config and experimentation. Choose from self-hosted or cloud deployment options."
notion_id: 42d54f1c-7d23-817c-851e-d1b6a53bff42
notion_url: https://app.notion.com/p/Flagsmith-flagsmith-Flagsmith-is-an-open-source-feature-flag-platform-with-remote-config-and-experi-42d54f1c7d23817c851ed1b6a53bff42
last_edited: 2026-12-05T05:57:00.000Z
source_url: https://github.com/Flagsmith/flagsmith
tags: ["English", "DevOps", "Feature Flag", "Remote Access", "Software Development", "A/B Testing", "Integration", "Cloud", "Open Source", "Tool", "Service", "GitHub"]
---
![image](https://github.com/Flagsmith/flagsmith/raw/main/static-files/flagsmith-cover.png)

![image](https://camo.githubusercontent.com/a5f7661eb03688886685539aaceae658173f9945c6759dc9ecc3efeaa6dfa300/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f73746172732f666c6167736d6974682f666c6167736d697468)

![image](https://camo.githubusercontent.com/4f0d69fd1825d0c0a4f5c558bc39ad9fd3926aaa60270cdd592623328525702f/68747470733a2f2f696d672e736869656c64732e696f2f646f636b65722f70756c6c732f666c6167736d6974682f666c6167736d697468)

![image](https://camo.githubusercontent.com/dc8d9a7504c3749e46466114a5f7dd5426c6606c53196f3aa5c82c562c222ed3/68747470733a2f2f696d672e736869656c64732e696f2f646f636b65722f696d6167652d73697a652f666c6167736d6974682f666c6167736d697468)

![image](https://camo.githubusercontent.com/6c252e20b4999ceb2bd684c6e9bfca85591225e1ccdb6ca4c99f880b15b07f86/68747470733a2f2f696d672e736869656c64732e696f2f646973636f72642f353137363437383539343935393933333437)

![image](https://camo.githubusercontent.com/539d63a6d1ad94faaa6ccfed9dd69a9571d74d6183be1c4f4d97386854205fa4/68747470733a2f2f636f6465636f762e696f2f67682f466c6167736d6974682f666c6167736d6974682f6272616e63682f6d61696e2f67726170682f62616467652e7376673f746f6b656e3d49794769693756536463)

![image](https://camo.githubusercontent.com/10f71d1c2d5319d46bdf77a0f465d31c70dea8633b49d15e4701ff3b49135d4b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d4253445f332d2d436c617573652d626c75652e737667)

![image](https://camo.githubusercontent.com/4acc90bca2b84768822fd9f89764b65a29cc0bf64d85d56892631ba01c265999/68747470733a2f2f6465706f742e6465762f6261646765732f6275696c742d776974682d6465706f742e737667)

## Flagsmith: Open-source feature flags, remote config, and experimentation you can run anywhere.

Flagsmith is an open-source feature management platform that offers remote configuration and experimentation solutions. Choose from three deployment options: self-hosted (available as our free open-source build or a fully supported Enterprise edition), private cloud, and cloud.

As an open-source solution, Flagsmith provides flexibility and greater control over your choices. Thanks to our partnership with [OpenFeature](https://openfeature.dev/), you are never locked into one vendor.

With Flagsmith, you can evolve how your team releases software. Roll out, segment, experiment, and optimise with granular control. Stay secure by self-hosting, or choosing our private cloud deployment option.

- Feature flags: Release features behind the safety of a feature flag
- Make changes remotely: Easily toggle individual features on and off, and make changes without deploying new code
- A/B testing: Use segments to run A/B and multivariate tests on new features
- Segments: Release features to beta testers, collect feedback, and iterate
- Organisation management: Stay organised with orgs, projects, and roles for team members
- SDKs and frameworks: Choose from 15+ popular languages like TypeScript, .NET, Java, and more. Integrate with any framework, including React, Next.js, and more
- Integrations and MCP server: Use your favourite tools with Flagsmith

Flagsmith makes it easy to create and manage feature flags across web, mobile, and server-side applications. Just wrap a section of code with a flag, and then use Flagsmith to toggle that feature on or off for different environments, users, or user segments.

## See Flagsmith in action

If you want a step-by-step demonstration of how to get started with Flagsmith, why not [try our interactive demo](https://www.flagsmith.com/demo).

![image](https://github.com/Flagsmith/flagsmith/raw/main/static-files/ReadMe_Demo.gif)

## Get up and running with Flagsmith in less than a minute:

```plain text
curl -o docker-compose.yml https://raw.githubusercontent.com/Flagsmith/flagsmith/main/docker-compose.yml
docker-compose -f docker-compose.yml up
```

Once the containers are up, open [http://localhost:8000](http://localhost:8000/). On a fresh install, the dashboard walks you through creating your admin account and your first organisation (learn more about Flagsmith terminology in our [data model docs](https://docs.flagsmith.com/flagsmith-concepts/data-model)).

## Check a feature flag in your code

Once Flagsmith is running, checking a flag takes one function call. Here's how it looks in JavaScript:

```plain text
import flagsmith from 'flagsmith';
flagsmith.init({
  environmentID: '<your environment key>',
  onChange: () => {
    if (flagsmith.hasFeature('show_demo_button')) {
      // show the new feature
    }
  },
});
```

As this example runs in the browser, you should use your client-side environment key. Server-side keys must stay secret and never appear in browser code.

Follow the [quick start guide](https://docs.flagsmith.com/getting-started/quick-start) for the full walkthrough, or pick your language from our [SDK docs](https://docs.flagsmith.com/integrating-with-flagsmith/sdks) to see the same thing in Python, Java, Go, .NET, and more.

![image](https://github.com/Flagsmith/flagsmith/raw/main/static-files/screenshot.png)

## Contribute to Flagsmith Open Source

We love contributions from the community and are always looking to improve our [open-source feature management platform](https://www.flagsmith.com/)! Here are our [contribution guidelines](https://docs.flagsmith.com/project-and-community/contributing).

## Flagsmith hosted SaaS

You can try our hosted version for free at [app.flagsmith.com/signup](https://app.flagsmith.com/signup).

## Community Resources

- [Visit our docs](https://docs.flagsmith.com/)
- [Chat with other developers on Discord](https://discord.com/invite/hFhxNtXzgm)
- If you need help getting up and running, [get in touch](https://www.flagsmith.com/contact-us)

## Available SDKs

### Client side ([docs](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks))

- [JavaScript](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/javascript)
- [React](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/react)
- [Next.js and SSR](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/nextjs-and-ssr)
- [Android](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/android)
- [iOS](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/ios)
- [Flutter](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/client-side-sdks/flutter)

### Server side ([docs](https://docs.flagsmith.com/integrating-with-flagsmith/sdks/server-side))

- [Python](https://github.com/Flagsmith/flagsmith-python-client)
- [Java](https://github.com/Flagsmith/flagsmith-java-client)
- [.NET](https://github.com/Flagsmith/flagsmith-dotnet-client)
- [Node.js](https://github.com/Flagsmith/flagsmith-nodejs-client)
- [Ruby](https://github.com/Flagsmith/flagsmith-ruby-client)
- [PHP](https://github.com/Flagsmith/flagsmith-php-client)
- [Go](https://github.com/Flagsmith/flagsmith-go-client)
- [Rust](https://github.com/Flagsmith/flagsmith-rust-client)
- [Elixir](https://github.com/Flagsmith/flagsmith-elixir-client)

### Using OpenFeature

Prefer the vendor-neutral route? You can use Flagsmith through [OpenFeature](https://openfeature.dev/) with providers for the following languages:

- [Go](https://github.com/open-feature/go-sdk-contrib/tree/main/providers/flagsmith)
- [Java](https://github.com/open-feature/java-sdk-contrib/tree/main/providers/flagsmith)
- [JavaScript (client-side)](https://github.com/open-feature/js-sdk-contrib/tree/main/libs/providers/flagsmith-client)
- [JavaScript (server-side)](https://github.com/open-feature/js-sdk-contrib/tree/main/libs/providers/flagsmith)
- [Kotlin](https://github.com/Flagsmith/flagsmith-openfeature-provider-kotlin)
- [.NET](https://github.com/open-feature/dotnet-sdk-contrib/tree/main/src/OpenFeature.Contrib.Providers.Flagsmith)
- [Python](https://github.com/Flagsmith/flagsmith-openfeature-provider-python)
- [Ruby](https://github.com/open-feature/ruby-sdk-contrib/tree/main/providers/openfeature-flagsmith-provider)
- [Rust](https://github.com/open-feature/rust-sdk-contrib/tree/main/crates/flagsmith)

Check out the [OpenFeature docs](https://docs.flagsmith.com/integrating-with-flagsmith/openfeature) for setup.

## Open-Source Philosophy

The majority of our platform is open source under the [BSD-3-Clause license](https://github.com/Flagsmith/flagsmith?tab=BSD-3-Clause-1-ov-file#readme). A small number of repositories are under the MIT license.

We built Flagsmith as the open-source feature flag tool we needed but couldn't find on GitHub. Our core functionality stays open, always. Read our [open letter to developers](https://www.flagsmith.com/about-us).

## Open Source vs Paid

As our core functionality is open, you can use our open-source feature flag and remote config management platform no matter what. Enterprise-level governance and management features are available with a valid Flagsmith Enterprise license.

To learn more, [contact us](https://www.flagsmith.com/contact-us) or see our [version comparison](https://docs.flagsmith.com/version-comparison).

## Contributors

Thank you to the open-source community for your contributions and for building this with us!

![image](https://camo.githubusercontent.com/6e9962783a655c3b43cdaa9f6ed9aff488953d583feb67c557f371fc47e88e23/68747470733a2f2f636f6e747269622e726f636b732f696d6167653f7265706f3d666c6167736d6974682f666c6167736d697468)

Made with [contrib.rocks](https://contrib.rocks/).
