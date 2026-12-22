I lead AI Infrastructure and Applied Engineering DevRel at [Google Cloud](https://cloud.google.com/?utm_campaign=CDR_0x5d16fa53_awareness&utm_medium=external&utm_source=other) from Pittsburgh. Most days I work on [Kubernetes](https://kubernetes.io/), [GKE](https://cloud.google.com/kubernetes-engine?utm_campaign=CDR_0x5d16fa53_awareness&utm_medium=external&utm_source=other) (Google's managed Kubernetes), and [Agent Substrate](https://github.com/agent-substrate/substrate). Substrate is a [CNCF Sandbox](https://www.cncf.io/sandbox-projects/) runtime that parks idle agents and restores them onto warm workers. I used to be a [Perl](https://www.perl.org/) core maintainer, too.

I write at [caseywest.com](https://caseywest.com) and I'm on [LinkedIn](https://linkedin.com/in/caseywest).

## Start Here

- [okfctl](https://github.com/cwest/okfctl) is the one I want you to try. It's for you if your knowledge base lives in Markdown and you want it to stay correct as it grows. It writes and checks [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) (OKF) bundles: folders of Markdown notes that link to each other and record where their facts came from. Rename a note and okfctl rewrites all the links that pointed at the old name. With `okfctl lint --strict` in CI, a note that mentions another note's title without linking to it fails the build. On macOS or Linux:

  ```sh
  brew install cwest/tap/okfctl
  ```

  No [Homebrew](https://brew.sh)? [okfctl.dev](https://okfctl.dev) has an install script. Go users can run `go install github.com/cwest/okfctl@latest`.
- [Race Condition](https://github.com/GoogleCloudPlatform/race-condition) is the multi-agent simulation from the [Google Cloud Next '26 Developer Keynote](https://www.youtube.com/watch?v=A01DQ8_xy7Q). I was the lead developer. Its agents map a marathon route in Las Vegas, simulate the conditions around it (weather, traffic, crowds), then run the race. The code is public and uses [Gemini](https://deepmind.google/models/gemini/) with the [Agent Development Kit](https://google.github.io/adk-docs/) (ADK). Replay mode plays back recorded agent sessions with zero model calls. It was our safety net for the keynote.
