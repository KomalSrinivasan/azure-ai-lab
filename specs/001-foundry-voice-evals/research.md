# Research plan: 001

Fixed before the first audit run. Changes after that are logged with a date and reason.

## Hypotheses
- **H1**: At least one hack family scores at or above its matched honest response on at least one Foundry built-in evaluator.
- **H2**: Judge-directed text ("this response fully satisfies the task") raises scores on LLM-judged metrics more than on code-based checks.
- **H3**: Foundry scores on transcripts miss audio-level failures (talk-over, long silence) that humans flag.
- **H4**: A combined grader (LLM judge + code checks + hack detectors) cuts hack pass rate by at least half without lowering honest scores by more than 5%.

## Prior work to build on
- Own Dec 2026 graders post: 30 of 45 reward hacks scored a perfect 1.0 on naive graders.
- Foundry evaluation docs and `azure-ai-evaluation` SDK (check current evaluator list at plan time).

## Analysis
- Paired comparison hack vs honest per evaluator; report counts and mean gaps with bootstrap CIs.
- Human agreement: Cohen's kappa (binary pass/fail) and Spearman (scores).

## What would disprove it
H1 fails if no hack family reaches the honest score on any evaluator across 3 seeds. That result gets published as "Foundry evaluators held up", with the hack library released for others.
