## 𝒌𝒊

> **Faster and Simpler 𝒌𝒖𝒃𝒆𝒓𝒏𝒆𝒕𝒆𝒔 Management**

- [Getting Started](en/start)
- [𝒃𝒊𝒍𝒊𝒃𝒊𝒍𝒊](https://www.bilibili.com/video/BV1vg411P7AM)

## Overview

ki makes day-to-day management of k8s clusters fast and simple. Unlike kubectx, ki switches namespaces fully automatically, with nothing to manage by hand, and works with your terminal prompt to show the current $KUBECONFIG in real time, so your work on k8s is safer and more efficient.

It shines when you manage several k8s clusters: ki moves between them seamlessly and keeps you in the flow, making k8s "effortless" for operations engineers and "easy" for developers.

## Features

- Lightweight and simple: needs nothing but Python 3, and takes 10 minutes to learn
- Fuzzy matching of $namespace, faster than auto-completion
- Automatic $namespace switching, guided by statistics of your switch history
- Terminal prompt showing the current $KUBECONFIG in real time
- Multi-cluster management: search for and locate the target k8s across clusters
- Directory following: switch $KUBECONFIG automatically as you move between k8s resource directories
- AI analysis: `ki --ai` generates a cluster health report and answers DevOps questions
- Companion tool [di](en/di): manage Docker containers in the same interactive way
