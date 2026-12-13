---
title: "DeepL Writeを他校正ツールと比較"
date: 2023-01-20T00:00:00+09:00
draft: false
tags: ["研究", "英語執筆", "アーカイブ"]
summary: "DeepL Write と Grammarly、ChatGPT の英文校正結果を比較したメモです。"
---

最終更新: 2023-01-20, ChatGPTの校正を追加

DeepL Write ([https://www.deepl.com/ja/blog/introducing-deepl-write](https://www.deepl.com/ja/blog/introducing-deepl-write))というのが公開された。これは文章作成をサポートしてくれるツールで、文法間違いの訂正や、より良い言い回しの提案をしてくれる。

既存の似たツールにGrammarly ([https://app.grammarly.com/](https://app.grammarly.com/)) がある。これも文法間違いやより良い表現の指摘をしてくれる。

またChatGPT([https://openai.com/blog/chatgpt/](https://openai.com/blog/chatgpt/))もprompt次第で英文校正をしてくれる。詳細は後で。

ここでは新登場のDeepL Writeを試しつつ、Grammarly、ChatGPTとの比較をしてみたい。

日本語原文からDeepL翻訳で作った英文を、Grammarly (有料プラン)、ChatGPT(無料)、DeepL Write (beta) とでそれぞれ修正してみる。

### 日本語原文

視覚研究において、解剖学的構造を機能と対応付けることは重要な課題である。霊長類において、網膜S錐体由来の視覚情報（青色刺激）は外側膝状体K層へ選択的に投射されている。したがって外側膝状体K層には青色刺激に応答する細胞が局在している可能性が高い。しかし、K層に青応答細胞が局在しているかマカクザルで直接示した研究は存在しない。これはK層が脳深部の微小な構造であるため、高い空間分解能での記録と記録部位の特定が難しいためである。我々はニホンザルを対象に、独自に開発した低侵襲高精細マーキング手法と細胞外シングルユニット記録によって、外側膝状体における青色応答細胞の局在を調べた。記録ユニットは錐体入力を分離する色刺激によって分類された。ユニットが青色（S+）に選択的応答した場合は、その記録位置で記録電極に双極パルス電流を印加し、電極先端から剥がれた酸化物によってマーキングした。マーキングは、ニスル染色した脳スライスを暗視野観察することで明瞭に特定できた。その結果、全てのマーキング点が外側膝状体のK層に位置していたこが分かった。以上から、外側膝状体において青色刺激に応答する細胞はK層に局在することが示された。

### DeepL翻訳 (Proプラン、用語集や手作業で語彙だけ手直しした)

In vision research, mapping anatomical structure to function is an important issue. In primates, visual information derived from retinal S cones is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responsive to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, there are no direct studies in macaque monkeys showing that blue-responsive cells are localized in the K layer. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells in the lateral geniculate nucleus in *Macaca fuscata* using a proprietary minimally invasive high-definition marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were clearly identified by dark-field observation of Nissl-stained brain slices. The results showed that all marking points were located in layer K of the lateral geniculate nucleus. These results indicate that cells that respond to blue stimuli in the lateral geniculate nucleus are localized in the K layer.

上記、意味はわかるけど、ところどころあまり論文で見ないような(そして私にはこれが適切な英語表現なのかわからない)表現がある。

ひとまず、サジェストされた書き換え候補をできる限り適用してみる。

選ぶ書き換え候補は、意味が異なる書き換えにならないように、かつできるだけ簡潔な文章になるように決める。

---

## Grammarly: Domain=Academic, Type=Report, Format=APA

<div class="notion-columns">
<div class="notion-column">

### Before

In vision research, mapping anatomical structure to function is an important issue. In primates, visual information derived from retinal S cones is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responsive to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, there are no direct studies in macaque monkeys showing that blue-responsive cells are localized in the K layer. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells in the lateral geniculate nucleus in *Macaca fuscata* using a proprietary minimally invasive high-definition marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were clearly identified by dark-field observation of Nissl-stained brain slices. The results showed that all marking points were located in layer K of the lateral geniculate nucleus. These results indicate that cells that respond to blue stimuli in the lateral geniculate nucleus are localized in the K layer.

</div>
<div class="notion-column">

### After

In vision research, mapping anatomical structure to function is an important issue. In primates, visual information derived from retinal S cones is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responsive to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, no direct studies in macaque monkeys show that blue-responsive cells are localized in the K layer. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and identify the recording site. We investigated the localization of blue response cells in the lateral geniculate nucleus in *Macaca fuscata *using a proprietary minimally invasive high-definition marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were identified by dark-field observation of Nissl-stained brain slices. The results showed that all marking points were located in layer K of the lateral geniculate nucleus. These results indicate that cells that respond to blue stimuli in the lateral geniculate nucleus are localized in the K layer.

</div>
</div>

書き換え以外の注文は以下のとおり。受動態と”This is because\~”についての注意。

![](media-01.png)

---

## ChatGPT

<div class="notion-columns">
<div class="notion-column">

### Before

In vision research, mapping anatomical structure to function is an important issue. In primates, visual information derived from retinal S cones is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responsive to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, there are no direct studies in macaque monkeys showing that blue-responsive cells are localized in the K layer. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells in the lateral geniculate nucleus in *Macaca fuscata* using a proprietary minimally invasive high-definition marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were clearly identified by dark-field observation of Nissl-stained brain slices. The results showed that all marking points were located in layer K of the lateral geniculate nucleus. These results indicate that cells that respond to blue stimuli in the lateral geniculate nucleus are localized in the K layer.

</div>
<div class="notion-column">

### After

In the field of vision research, a crucial matter <span class="notion-bg-green">pertains to</span> the correlation of anatomical structure with function. In primates, visual information sourced from retinal S cones is specifically directed to layer K of the lateral geniculate nucleus. Thus, it is highly probable that cells that are responsive to blue stimuli are <span class="notion-bg-green">situated within</span> layer K of the lateral geniculate nucleus. However, there have been no direct studies in macaque monkeys demonstrating that blue-responsive cells are <span class="notion-bg-green">situated within</span> the K layer. This is because layer K is a small,<span class="notion-bg-red"> deep-seated</span> structure within the brain, <span class="notion-bg-green">making it challenging</span> to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells within the lateral geniculate nucleus of Macaca fuscata utilizing a <span class="notion-bg-green">proprietary</span>, minimally invasive <span class="notion-bg-green">high-definition</span> marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were clearly identified by dark-field observation of Nissl-stained brain slices. The results indicated that all marking points were located within layer K of the lateral geniculate nucleus. These findings suggest that cells that respond to blue stimuli within the lateral geniculate nucleus are <span class="notion-bg-green">situated within</span> the K layer.

</div>
</div>

Prompt入力から2-3分くらいで返してくれた。本来は何度も手直しと入力を繰り返すらしいが、とりあえず1回だけ。

緑のハイライトは論文であまり見たことない、あるいは変えたほうがいいと思った表現、赤のハイライトは間違いだろうという表現を後からつけたもの。もしかしたらこれがより適切なのかもしれないが。

Promptは以下。ソースは[http://www.ortho.m.chiba-u.jp/research\_tips/4709](http://www.ortho.m.chiba-u.jp/research_tips/4709)

I want you to act as an English translator, spelling corrector and improver. I will speak to you in any language and you will detect the language, translate it and answer in the corrected and improved version of my text, in English. I want you to replace my simplified A0-level words and sentences with more beautiful and elegant, upper level English words and sentences. Keep the meaning same, but make them more scientific and academic. I want you to only reply the correction, the improvements and nothing else, do not write explanations. My sentences are “**ここにDeepL訳文**”

---

### DeepL Write

<div class="notion-columns">
<div class="notion-column">

### Before

In vision research, mapping anatomical structure to function is an important issue. In primates, visual information derived from retinal S cones is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responsive to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, there are no direct studies in macaque monkeys showing that blue-responsive cells are localized in the K layer. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells in the lateral geniculate nucleus in *Macaca fuscata* using a proprietary minimally invasive high-definition marking technique and extracellular single-unit recording. Recording units were classified according to the color stimulus separating cone inputs. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. Markings were clearly identified by dark-field observation of Nissl-stained brain slices. The results showed that all marking points were located in layer K of the lateral geniculate nucleus. These results indicate that cells that respond to blue stimuli in the lateral geniculate nucleus are localized in the K layer.

</div>
<div class="notion-column">

### After

The mapping of anatomical structure to function is an important issue in vision research. In primates, S-cone visual information is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responding to blue stimuli are localized in layer K of the lateral geniculate nucleus. However, there are no direct studies in macaque monkeys showing that blue-responsive cells are localized in layer K. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and to identify the recording site. We investigated the localization of blue response cells in the lateral geniculate nucleus of Macaca fuscata using a proprietary minimally invasive high-resolution marking technique and extracellular single-unit recording. Recording units were classified by the cone inputs separating the chromatic stimuli. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. The marks were clearly identified by dark-field observation of Nissl-stained brain slices. The results showed that all of the labeling sites were located in the K layer of the lateral geniculate nucleus. These results suggest that cells responding to blue stimuli in the lateral geniculate nucleus are located in layer K.

</div>
</div>

あくまで書き換え候補のサジェストをしてくれるという感じ。書き換えは文全体か、単語かという単位で行える。文全体の言い換えのサジェストから選んだとて、そんなにClarityがより良くなっている気がしない。DeepLで作った英文だからか？

以上より、私の視点では、Grammarlyは文法間違いや不明瞭な部分に対するミクロな訂正**と指摘**をしてくれて、ChatGPTとDeepL Writeは単純により良い？文に書き換えてくれる、という感じであった。

個人的には、Grammarlyのほうが、なぜその表現が間違いなのか、あるいは不明瞭なのか、を教えてくれながら訂正の提案をしてくれるので印象が良い。

自分のプライドを捨ててこれらのツールを使い倒すならば、日本語で文章作成→DeepLで英訳→【①DeepL Write or ChatGPTで書き換え→②語彙等の手直し→③Grammarlyで校正→④納得いかなければ①へ】というやり方がよさそうである。

そして、結局どの表現がより良いのかを評価するためには、やはり自前の英語力が必要だなと再認識した。

DeepL Writeはベータ版なので、これから色々と機能が追加されることに期待している。

---

## おまけ: DeepL Write→Grammarly→ChatGPT→…

### DeepL→Grammarly

The mapping of anatomical structure to function is an important issue in vision research. In primates, S-cone visual information is selectively projected to layer K of the lateral geniculate nucleus. Therefore, it is highly likely that cells responding to blue stimuli are localized in layer K of the lateral geniculate nucleus. <span class="notion-bg-blue">However, no direct studies in macaque monkeys show that blue-responsive cells are localized in layer K. This is because layer K is a small structure deep in the brain, making it difficult to record with high spatial resolution and identify the recording site. </span>We investigated the localization of blue response cells in the lateral geniculate nucleus of Macaca fuscata using a proprietary minimally invasive high-resolution marking technique and extracellular single-unit recording. Recording units were classified by the cone inputs separating the chromatic stimuli. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. The marks were identified by dark-field observation of Nissl-stained brain slices. The results showed that all labeling sites were located in the K layer of the lateral geniculate nucleus. These results suggest that cells responding to blue stimuli in the lateral geniculate nucleus are located in layer K.

書き換えではないが、上記青マーカの文”However, no direct studies in \~”には”Hard-to-read sentence”というアドバイスがついた。不要な単語を除くか、二文に分けなさい、とのこと。

### →ChatGPT

In the<span class="notion-bg-green"> realm </span>of vision research, the correlation between anatomical structure and function is a significant issue. In primates, visual information derived from S-cones is selectively projected to layer K of the lateral geniculate nucleus. Thus, it is highly probable that cells that respond to blue stimuli are situated within layer K of the lateral geniculate nucleus. However, there have been no direct studies in macaque monkeys demonstrating that blue-responsive cells are situated within layer K. This is due to the fact that layer K is a small, deep-seated structure within the brain, making it challenging to record with high spatial resolution and to identify the site of recording. We investigated the localization of blue response cells within the lateral geniculate nucleus of Macaca fuscata utilizing a proprietary, minimally invasive high-resolution marking technique and extracellular single-unit recording. Recording units were classified according to the cone inputs separating the chromatic stimuli. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. The marks were identified by dark-field observation of Nissl-stained brain slices. The results indicated that all labeling sites were located within layer K of the lateral geniculate nucleus. These findings suggest that cells responding to blue stimuli within the lateral geniculate nucleus are situated within layer K.

### →手直し→Grammarly

In vision research, the correlation between anatomical structure and function is a significant issue. In primates, visual information derived from S-cones is selectively projected to K layers of the lateral geniculate nucleus (LGN). Thus, it is highly probable that cells that respond to blue stimuli are localized in K layers of the LGN. However, there have been no direct studies in macaque monkeys demonstrating that blue-responsive cells are localized in K layers. This is due to the fact that K layers is a small structure within the deep brain, making it difficult to record with high spatial resolution and to identify the  recording site. We investigated the localization of blue response cells within the LGN of Macaca fuscata utilizing a unique, minimally invasive high-resolution marking technique and extracellular single-unit recording. Recording units were classified according to the cone inputs separating the chromatic stimuli. If a unit responded selectively to blue (S+), a bipolar pulsed current was applied to the recording electrode at that recording site and marked by oxide stripped from the electrode tip. The marks were identified by dark-field observation of Nissl-stained brain slices. The results indicated that all labeling sites were located within K layers of the LGN. These findings suggest that cells responding to blue stimuli within the LGN are localized in K layers.

### →ChatGPT

In the field of vision research, the correlation between anatomical structure and function is a paramount concern. In primates, visual information derived from S-cones is selectively projected to K layers of the lateral geniculate nucleus (LGN), indicating a high probability that cells that respond to blue stimuli are localized within K layers of the LGN. However, previous research has failed to provide direct evidence of this localization in macaque monkeys, due to the small size and deep location of the K layers, making it challenging to record with high spatial resolution and accurately identify the recording site. Our study employed a novel, minimally invasive high-resolution marking technique and extracellular single-unit recording to investigate the localization of blue-responsive cells within the LGN of Macaca fuscata. Recording units were classified based on cone inputs and chromatic stimuli, and units that responded selectively to blue (S+) were marked at the recording site via bipolar pulsed current applied to the electrode, with marks identified via dark-field observation of Nissl-stained brain slices. Our findings indicate that all labeling sites were located within K layers of the LGN, providing evidence that cells responding to blue stimuli within the LGN are localized in K layers.

// GrammarlyとChatGPTとでそれぞれ譲らない部分(英語表現)が見えてきた。Grammarlyを優先させる。

[https://count.cohu.dev/embed](https://count.cohu.dev/embed)
