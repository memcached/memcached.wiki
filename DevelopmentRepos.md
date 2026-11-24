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
  community and paid customers, we must understand it. The copyright on
  the code must be clear. That said, some trivial changes are unavoidable,
  especially if submitted from outside contributors.

### For contributors using AI

- Lead with the problem, be concise. We do not need detailed breakdowns of how
  the code works; provide a one or two sentence description of the problem. We
  do not want to read extremely long automated messages.
- We greatly prefer you submit an issue with a short description of the
  problem rather than pull requests with generated code.
- If you do send generated code, please disclose that you have used AI and
  details of the model and model release.
- Do not generate fully automated issues or pull requests, review before
  submission.
- If we respond to an issue or pull request we expect to talk to a human. **Do
  not proxy between us and an AI**
- Touching up language is fine, but so is posting in your native language; if
  one of us has to use a translater, it is better for the maintainers to have
  the opportunity to try multiple sources of translation. AI translation means
  we lose the original text and any context with it.

## AI Policy reasoning

Most generated issues and PR's come from short prompts against the AI 
system the contributor chose. If that's how it's going to be, we would prefer
to write the code ourselves. If a maintainer chooses to use AI, they will do so
with full understanding of the project. A maintainer will have custom skills,
build systems and other resources available to both write and validate the
code that the outside contributor might not. We do, however, prefer to hand
write the code in this repository. It is important that the code stay concise
and well understood.

Code review and issue discussions used to serve two main functions:

1. A method for the maintainers of this project to learn the needs of the
   community; both immediate problems and their use cases to help align for
   future needs.

2. A community education effort; code review raises the abilities of both the
   maintainer and the contributor. With AI neither of these things happen.

None of these things typically happen with AI contributions, with the vast
majority of submissions coming from non-users or non-humans entirely. We
reserve the right to check the motivations behind submissions.

## Repository Branches

The `master` tree in the central repo should always match the latest released
code, or is otherwise release quality.

The `next` tree is the integration branch for the next proposed release. As
PR's are tested/reviewed they are committed into this branch. If you are doing
feature work, please fork from and issue PR's against `next` if possible.

