# Contributing to memcached

- Contributors are responsible for _all_ code submissions.
- Contributors are responsible for ensuring code complies with our License.
- Memcached takes a slow, deliberate development cycle targeting monthly releases.
- Maintainers reserve the right to close any issue or PR for any reason.

While we understand many people will run automated bug hunting operations
against this project, we **will prioritize** requests made by actual users of
the software. If you are not a user of memcached or otherwise dependent on it
we may close your request.

## Generative AI Policy

- Memcached is largely hand written code. In order to support it, for both the
  community and paid customers, we must understand it.
- That said, some trivial changes are unavoidable:
  - Changes roughly 10 lines or less with no other obvious implementation, or
    no alternative which is _less complex_.
  - Documentation notes or bugs best explained by showing why the existing
    line of code is broken.

### For contributors using AI

- Lead with the problem, be concise. We do not need detailed breakdowns of how
  the code works; provide a one or two sentence description of the problem. We
  do not want to read extremely long automated messages.
  - For example: AI will start with walking directions to a remote
    destination. What we are looking for is _a reason to go there in the first
    place_
- You may submit only issues with a short description of the
  problem and _no nontrivial code_. PR's are only for maintainers and allowed
  individuals.
- If you do send generated code, please disclose that you have used AI and
  details of the model and model release.
- Do not generate fully automated issues or pull requests, review before
  submission.
- Do not submit drive-by comments with AI analysis on open issues or PR's; it
  is not useful to the maintainers.
- If we respond to an issue or pull request we expect to talk to a human. **Do
  not proxy between us and an AI**
- Touching up language is fine, but so is posting in your native language; if
  one of us has to use a translator, it is better for the maintainers to have
  the opportunity to try multiple sources of translation. AI translation means
  we lose the original text and any context with it.

### Security bugs

Security bugs should be filed directly to github issues. Our view is if one AI
can find it they all can, so there is no point in keeping them secret any
longer. Memcached is not designed to be exposed directly to the internet.
EXCEPT FOR REMOTE CODE EXECUTION FAULTS (RCE). If an RCE is found, _and
proven_, please contact the maintainers privately. Unfounded RCE's, OOMs,
segfaults, hangs, crashes, infinite loops, etc, that are not likely to be hit
by a real user will be deprioritized or closed.

### Triviality of bugs

While we appreciate a nice clean bug-free codebase, AI is able to find bugs
with an unhinged level of pedantry. If a bug is extremely unlikely to be hit
in reality, we will not spend time on fixing it. For example, if a start
argument is given a value that would never work at all, but it crashes instead
of throws an error, we are going to leave that alone. It may get fixed as we
work on the code natrually.

## AI Policy reasoning

Most generated issues and PR's come from short prompts against the AI 
system the contributor chose. If that's how it's going to be, we would prefer
to write the code ourselves. If a maintainer chooses to use AI, they will do so
with full understanding of the project. A maintainer will have custom skills,
build systems and other resources available to both write and validate the
code that the outside contributor might not. We do, however, prefer to hand
write the code in this repository. It is important that the code stay concise
and well understood.

Code review and issue discussions used to serve a few main functions:

1. A method for the maintainers of this project to learn the needs of the
   community; both immediate problems and their use cases to help align for
   future needs.

2. A community education effort; code review raises the abilities of both the
   maintainer and the contributor.

None of these things typically happen with AI contributions, with the vast
majority of submissions coming from non-users or non-humans entirely. We
reserve the right to check the motivations behind submissions.

## Repository Branches

The `master` tree in the central repo should always match the latest released
code, or is otherwise release quality.

The `next` tree is the integration branch for the next proposed release. As
PR's are tested/reviewed they are committed into this branch. If you are doing
work, please fork from `next`.

