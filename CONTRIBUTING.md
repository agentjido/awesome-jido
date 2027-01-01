# Contribute to Awesome Jido

We welcome public projects that use Jido, Jidoka, ReqLLM, or LLMDB.
You can suggest your own project. Add projects that use Jidoka to **Built with Jido**. If they also use ReqLLM directly, choose **Built with Jido and ReqLLM**.

## Suggest a project

Open an issue or a pull request. Include the project URL, a short description, and a link to the dependency declaration or source code.

For example, [Vibe's mix.exs](https://github.com/elixir-vibe/vibe/blob/HEAD/mix.exs) declares both `jido` and `req_llm`. This puts Vibe in **Built with Jido and ReqLLM**.

## Add an entry

1. Check the README for an existing entry.
2. Choose one section based on the packages the project uses directly. For Jido V3, actions, signals, and AI reasoning are part of `jido`. Choose **Built with Jido and ReqLLM** if the project also uses `req_llm` directly.
3. Sort by owner and repository name. Update the section count in the directory. Use this format.

   ```markdown
   - [owner/repo](https://github.com/owner/repo) - Describe what the project does.
   ```

4. Add the project to the matching section in [SOURCES.md](SOURCES.md). Link to the dependency declaration at a specific commit.
5. Check the links. Put the evidence in the pull request description. For Jido projects, include the version or Git reference. If you claim V3 support, link to a build or test that uses Jido 3.x.

For a public example or a Hex package, link directly to the example or release. List archived repositories separately.

For a correction or a broken link, identify the entry and include the replacement link if available.
