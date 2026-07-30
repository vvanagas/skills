# RESOURCES.md Format

`RESOURCES.md` is the curated set of trusted sources for this topic. Knowledge for explainers should be drawn from here, not from parametric guesses. Wisdom comes from the communities listed here.

## Structure

```md
# {Topic} Resources

## Knowledge

- [Book: _The Science and Practice of Strength Training_ — Zatsiorsky & Kraemer](https://example.com)
  Foundational text on programming and adaptation. Use for: anything to do with periodisation, recovery, intensity zones. Verified: 2026-01-14.
- [Article: "How Much Should I Train?" — Greg Nuckols (Stronger By Science)](https://example.com)
  Evidence-based review of volume landmarks. Use for: weekly set targets per muscle group. Verified: 2026-03-02.

## Wisdom (Communities)

- [r/weightroom](https://reddit.com/r/weightroom)
  High-signal subreddit, moderated against bro-science. Use for: programme critique, plateau troubleshooting. Verified: 2026-03-02.
- Local: Tuesday strength class at {gym name}
  Use for: real-time coaching feedback on lifts. Verified: 2026-02-20.
```

## Rules

- **High-trust only.** Prefer primary sources, recognised experts, peer-reviewed work, and communities with strong moderation. If a resource is marketing dressed as education, leave it out.
- **Annotate every entry.** A bare link is useless in three months. Add one line: what it covers and when to reach for it.
- **Date every entry, and re-verify the dated ones.** Append `Verified: YYYY-MM-DD` to each annotation, recording when its claims were last checked against the source rather than recalled. This rule exists because the skill's central commitment — never teach from parametric knowledge, cite everything — is defeated just as thoroughly by a citation that has silently aged as by no citation at all. A source that was right two years ago and is wrong today produces a confidently wrong lesson with a link attached.

  Re-verify before a resource is used to justify a rule or a claim in a lesson, and treat these as high-risk: anything version-dependent (a framework's current behaviour, an API's shape), anything about a moving ecosystem's "best practice", and community links, which rot fastest. Where a claim depends on a version, **name the version in the annotation** so a future reader knows what to re-check against.
- **Group by Knowledge / Wisdom.** Mirrors the philosophy in [SKILL.md](./SKILL.md). It is fine for a resource to appear in only one group.
- **Surface gaps explicitly.** If no good resource exists for an area the mission needs, write a `## Gaps` section listing what is missing. This drives future search.
- **Prune ruthlessly.** A resource that turned out to be wrong, shallow, or off-mission should be removed, not buried. Better five sharp sources than thirty mediocre ones.
- **Record community preferences.** If the user has opted out of joining communities, note it here so future sessions don't keep proposing them.
