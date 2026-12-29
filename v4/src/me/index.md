---
title: Kazuyoshi Kato / 加藤 和良
---
# Kazuyoshi Kato / 加藤 和良

Hello! My name is Kazuyoshi Kato. I'm a Japanese software developer in Seattle, Washington.

I bought this domain, [8-p.info](https://8-p.info/) in 2003. I was a college student in Japan at that time. All cool hackers were having cool domains, so I wanted mine.

I'm @kzys on [GitHub](https://github.com/kzys/). I occasionally update [LinkedIn](https://www.linkedin.com/in/kazuyoshi/). These days I use <a rel="me" href="https://bsky.app/profile/8-p.info">Bluesky</a> more than <a rel="me" href="https://indieweb.social/@kzys">Mastodon</a>.

## Now

I have my [Now](/now/) page.

## Work

I work for [Baseten](https://www.baseten.co/).

Before that, I worked for
[Fly.io](https://fly.io/),
[Amazon](https://www.aboutamazon.com/),
[Mixi](https://mixi.co.jp/),
[AIST](https://www.aist.go.jp/) and
[Community Engine](https://ja.wikipedia.org/wiki/コミュニティーエンジン).

My "base" [resume](resume.html) is available online.

## FAQ

<h3 id="kazu"><span data-name>Kaz</span>? <span data-name>Kazu</span>? <span data-name>Kato</span>?</h3>

I usually go by <span data-name>Kaz</span>. <span data-name>Kazuyoshi</span> is a [common](https://en.wikipedia.org/wiki/Kazuyoshi_Miura) [name](https://en.wikipedia.org/wiki/Tamori) in Japan, but a bit long for people outside Japan.
I used to go by <span data-name>Kazu</span> at Amazon, but dropped the last “u” to make it 25% shorter.
<span data-name>Kato</span> is okay too, but that's my family name.

<table class="name-readings">
<colgroup><col><col span="6"></colgroup>
<tr>
    <td></td>
    <th colspan="2">Family Name</th>
    <th colspan="4">Given Name</th>
</tr>
<tr lang="ja">
    <th lang="en">Kanji</th>
    <td>加</td>
    <td>藤</td>
    <td colspan="2">和</td>
    <td colspan="2">良</td>
</tr>
<tr lang="ja">
    <th lang="en">Hiragana</th>
    <td>か</td>
    <td>とう</td>
    <td>か</td>
    <td>ず</td>
    <td>よ</td>
    <td>し</td>
</tr>
<tr>
    <th>Roman</th>
    <td>Ka</td>
    <td>to</td>
    <td><strong>Ka</strong></td>
    <td><strong>z</strong>u</td>
    <td>yo</td>
    <td>shi</td>
</tr>
</table>

My name in kanji is <span data-name lang="ja">加藤和良</span>. <span data-name lang="ja">加藤</span> is my family name and <span data-name lang="ja">和良</span> is my given name.
In hiragana, it's <span data-name lang="ja">かとうかずよし</span>. The nice thing about hiragana is that you can tell how to pronounce my name just by looking at it.
In [Hepburn romanization](https://en.wikipedia.org/wiki/Hepburn_romanization), <span data-name lang="ja">かとう</span> becomes <span data-name>Kato</span> and <span data-name lang="ja">かずよし</span> becomes <span data-name>Kazuyoshi</span>.

That may be why I went by <span data-name>Kazu</span> in the beginning. I was thinking more about the letters than the pronunciation.

By the way, in Japanese we put the family name first. I used to do that even in English, but after living in the States for a while, I've gotten used to putting my given name first.
Then [the Japanese government decided to put the family name first even in English](https://www.reuters.com/article/us-japan-names/family-comes-first-japan-to-switch-order-of-names-in-victory-for-tradition-idUSKCN1VR1LE).
What a mess...

<script>
    // Each spanning cell branches to two equal halves in the next row.
    for (const cell of document.querySelectorAll(".name-readings [colspan]")) {
        const svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
        svg.setAttribute("aria-hidden", "true");
        svg.setAttribute("viewBox", "0 0 100 40");
        svg.setAttribute("preserveAspectRatio", "none");

        // Start in the middle and bend toward each child's center.
        const branch = x => `M50 0 C50 28 ${x} 12 ${x} 40`;
        const path = document.createElementNS(svg.namespaceURI, "path");
        path.setAttribute("d", [branch(25), branch(75)].join(" "));
        svg.append(path);
        cell.append(svg);
    }

    const readings = document.querySelector(".name-readings");
    for (const name of document.querySelectorAll("[data-name]")) {
        const parts = name.textContent === "Kaz"
            ? readings.querySelectorAll("strong")
            : findReading(name.textContent);
        name.addEventListener("mouseenter", () => {
            for (const part of parts) part.classList.add("highlight");
        });
        name.addEventListener("mouseleave", () => {
            for (const part of parts) part.classList.remove("highlight");
        });
    }

    // Find the consecutive cells that spell a name in any of the three scripts.
    function findReading(name) {
        for (const row of readings.rows) {
            const cells = Array.from(row.querySelectorAll("td"));
            for (let start = 0; start < cells.length; start++) {
                let text = "";
                for (let end = start; end < cells.length; end++) {
                    text += cells[end].textContent;
                    if (text === name) return cells.slice(start, end + 1);
                }
            }
        }
        return [];
    }
</script>
