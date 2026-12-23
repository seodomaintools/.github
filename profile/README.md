# <img src="img/ic-mark.svg" width="42" alt=""> SEODomainTools

Free tools that check a domain name, a website or an email setup, then tell you in plain words what's wrong and what to fix first.

Most website problems have boring causes. A certificate ran out. An email record has one typo. A robots.txt line from launch week is still telling Google to stay away. The facts are all public, but the usual tools hand you a wall of codes and leave the rest to you. We'd rather say "this is broken, here's the fix" and stop there.

**[Open SEODomainTools](https://seodomaintools.com/)**. Almost 80 tools, no account needed.

<img src="img/front.webp" width="900" alt="Three dials from our checks of the most-used domains: 16.7% block GPTBot, 61.3% enforce DMARC against fake email, and 33.7% of home pages have six SEO basics in place">

## <img src="img/ic-folder.svg" width="28" alt=""> The Two Projects Here

### <img src="img/ic-chart.svg" width="24" alt=""> [Research Data](https://github.com/seodomaintools/research-data)

How do the busiest sites on the web handle AI crawlers, fake email and basic SEO? We checked 10,000 domains and put the results in small files anyone can use. Writers can quote them. Developers can chart them. The scripts behind the home page numbers are there too, so you can run the same check yourself.

### <img src="img/ic-image.svg" width="24" alt=""> [Image Optimizer](https://github.com/seodomaintools/image-optimizer)

It shrinks photos for a website without sending them anywhere. Plenty of tools say that. We put the code out so you don't have to take our word for it.

## <img src="img/ic-search.svg" width="28" alt=""> What Surprised Us

- **Sites block AI training far more than AI search.** 16.7% keep out GPTBot, which gathers training data. Only 6.8% keep out the crawler behind ChatGPT search.
- **Fake email is still easy to send for a lot of domains.** 17.1% of domains that receive mail have no DMARC record, and another 21.4% have one that only watches.
- **Two out of three home pages miss a basic.** Just 33.7% have a sensible title, a description, one main heading, a canonical tag, a phone-friendly setup and a language set.
- **One in nine has no meta description.** That's 448 of the 4,031 home pages we could read.

## <img src="img/ic-wrench.svg" width="28" alt=""> Got a Problem Right Now?

| What's Happening | Start With |
|---|---|
| My email lands in spam | [Email DNS Checker](https://seodomaintools.com/email-dns-checker/) |
| My page doesn't show up in search | [Domain SEO Checker](https://seodomaintools.com/domain-seo-checker/) |
| I want to know which AI crawlers I let in | [AI Crawler Checker](https://seodomaintools.com/ai-crawler-checker/) |
| I need a name that isn't taken | [Domain Availability Checker](https://seodomaintools.com/domain-availability-checker/) |

## <img src="img/ic-source.svg" width="28" alt=""> Where the Answers Come From

| For | We Ask |
|---|---|
| DNS and email records | Public DNS, live, at the moment you check |
| Who registered a domain, and when it expires | The registry that runs that extension |
| Certificates, redirects and page checks | The website itself |
| The most-used domains in our reports | The [Tranco list](https://tranco-list.eu/) |

If a source doesn't answer, the tool says it doesn't know. [How We Know](https://seodomaintools.com/how-we-know/) names the source for every tool.

## <img src="img/ic-flag.svg" width="28" alt=""> Found Something Wrong?

Open an issue on either project and tell us what you expected to see. We fix mistakes and say what changed. The website's own code isn't on GitHub, but you can report a problem with the site here too, or through the [contact page](https://seodomaintools.com/contact/).
