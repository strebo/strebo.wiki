<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [Metrics](#metrics)
  - [1. Metric Tools](#1-metric-tools)
  - [2. Cyclomatic Complexity](#2-cyclomatic-complexity)
  - [3. Code Duplications](#3-code-duplications)
  - [4. Example for an Unresolved Metric](#4-example-for-an-unresolved-metric)
  - [5. Overall Improvement](#5-overall-improvement)
    - [5.1 Code Climate](#51-code-climate)
    - [5.2 SonarQube](#52-sonarqube)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Metrics
## 1. Metric Tools
We use Code Climate (it's also a Code Coverage Tool) and SonarQube as Metric Tools. Both are integrated in our deployment process by using Travis CI.

See our Travis Configuration File: <a href="https://github.com/strebo/strebo/blob/master/.travis.yml">https://github.com/strebo/strebo/blob/master/.travis.yml</a>

SonarQube: <a href="http://sonarqube.it.dh-karlsruhe.de/overview?id=5357">http://sonarqube.it.dh-karlsruhe.de/overview?id=5357</a>

Code Climate: <a href="https://codeclimate.com/github/strebo/strebo">https://codeclimate.com/github/strebo/strebo</a>

## 2. Cyclomatic Complexity

We analyzed our application regarding complexity. Complexity means the cyclomatic complexity which is defined as:
<blockquote>It is a quantitative measure of the number of linearly independent paths through a program's source code.</blockquote>
So we refactored <strong>/Strebo/Twitter.php</strong> because of Code Climate suggestion:

![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/Metrics_complexity_twitter_1.png)

This switch can be replaced with a simple associative array:

<img src="https://github.com/strebo/strebo/blob/master/documentation/Metrics_complexity_twitter_2.png?raw=true" alt="Metrics_complexity_twitter_2.png" />

So the Cyclomatic Complexity issue disappear. Instead of going through all alternatives with O(n), it's now O(1), thanks to array access. Also - the source code has much less lines of codes what improves the clarity of our code.

## 3. Code Duplications

We also analyzed our application regarding duplicated code. Dublicated code is defined by the following subsections:

**Identical code**

>When 2 or more blocks of code contain the exact same variable names and structure.

**Similar code**

>When 2 or more blocks of code contain the same structure, but have different contents (such as variable names or literal >values). This can help catch cases where a developer has copy and pasted a section of code, leaving the structure the >same, but adjusting some variable names for a different context.

The key figure – **Mass**

>"Mass" refers to the size of the duplicated code. Specifically, mass is determined by the size of a code block's [s-expression](https://en.wikipedia.org/wiki/S-expression), after it has been parsed into a node of an Abstract Syntax Tree (AST).

More information about the definition of duplications you will find here: [https://docs.codeclimate.com/docs/duplication](https://docs.codeclimate.com/docs/duplication) 

Here you can see Code Climates suggestion:

<img class="alignnone size-full wp-image-415" src="https://strebo.files.wordpress.com/2016/05/metrics_dublicated_code_twitter_11.png" alt="metrics_dublicated_code_twitter_11" width="449" height="463" />

We solved this problem by integrating the function formatTime($time) into the abstract class AbstractSocialNetwork. Each other social setwork class extends this class and is so able to use this function without the need to reimplement it:

<img class="alignnone size-full wp-image-416" src="https://strebo.files.wordpress.com/2016/05/metrics_dublicated_code_twitter_2.png" alt="metrics_dublicated_code_twitter_2" width="546" height="53" />

The resulting code of class Twitter and the other social network classes is much shorter now. It's also much easier now to change the logic of how the time is formatted because just a single class has to be modified.

The source code of this file can be found on GitHub: <a href="https://github.com/strebo/strebo/blob/master/Strebo/SocialNetworks/Twitter.php">https://github.com/strebo/strebo/blob/master/Strebo/SocialNetworks/Twitter.php</a>

## 4. Example for an Unresolved Metric

We decided to let the following issue unresolved. The reason is that it's not that obvious to refactor this code without making a mistake and we think it's okay since this code can be seen as completed. We don't expect it to change or to get more complex. It's an isolated piece of code.

<img class="alignnone size-full wp-image-393" src="https://strebo.files.wordpress.com/2016/05/codecomplexity1.png" alt="codecomplexity1" width="705" height="515" />

Source code can be found here: <a href="https://github.com/strebo/strebo/blob/master/js/DifferenceFilter.js">https://github.com/strebo/strebo/blob/master/js/DifferenceFilter.js</a>

## 5. Overall Improvement

The overall improvement of our code is shown in the following charts.

### 5.1 Code Climate

<img class="alignnone size-full wp-image-405" src="https://strebo.files.wordpress.com/2016/05/qualitybtime.png" alt="qualitybtime" width="968" height="678" />

### 5.2 SonarQube

The following chart shows the amount of issues by time:

![](https://s32.postimg.org/t3zlvu9ph/issuescounting.png)