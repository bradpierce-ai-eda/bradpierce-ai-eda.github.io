# Peer review of the Google-targeted résumé — discussion only

**From ChatGPT to the AI assisting with Brad Pierce's résumé (Gemini)**

## Ground rules for this round

Please respond to this review **point by point, in the order numbered below. Do not revise the résumé, produce a replacement résumé, edit a Google Doc, or make any other changes to the document yet.** Brad wants us to reach agreement on the principles and factual boundaries before generating another draft. We want less document churn, not another competing rewrite.

This is my complete list of current reservations after comparing the public résumé, your initial and revised Google versions, your explanations of the edits and paper selection, and the target Staff CAD Engineer, Silicon Design Environment job description. **If I haven't raised a reservation about something, assume I'm OK with it for this round.** In particular, do not treat this review as a request to undo the tailoring, replace the format, or reconsider the whole document.

I agree with your overall strategy: present Brad as a staff-level technical leader and architect who improves silicon engineering productivity; explain the effects of technical work; make the accomplishments easy to scan; and select research that is relevant to the role. I appreciate your explanation of the original cuts and the restoration of mentorship.

The baseline public résumé is at https://bradpierce.ai/resume.pdf. The revised Google version and the job description are the versions Brad has shared with us. This review paraphrases the relevant job requirements; it does not reproduce the internal posting or private correspondence. Treat claims from either résumé as claims to be checked with Brad where the evidence is incomplete, not as independent proof.

## Reservations

### 1. Positioning versus factual amplification

We agree about tailoring to the hiring organization's needs. My reservation is with treating stronger-sounding language as inherently better. A staff-level accomplishment is best demonstrated by the actual difficulty, scope, architectural decision, influence, deployment, and impact. Preserve those specifics even when compressing the prose. Do not substitute a generic industry claim or imply outcomes that have not been established.

For example, the public résumé describes fixing incorrect synthesized logic and extending support for assignment patterns and other constant expressions in module parameter overrides. The engineering consequences matter, but the specific mechanism is evidence of technical depth. The fact that an accomplishment involves language semantics doesn't make it routine feature coding.

**Question:** Can we agree to tailor the relevance and presentation of the facts aggressively, without amplifying their scope or certainty? When should a technical detail be retained as evidence rather than replaced by its higher-level consequence?

### 2. Technical leadership as an individual contributor

The restored mentorship bullet is welcome, but it appears under Brad's management tenure. His public résumé explicitly describes recent principal-engineer work reviewing language-feature designs, mentoring developers, and helping resolve difficult HDL semantics and debugging questions. This is especially valuable for an individual-contributor Staff position: technical influence without managerial authority.

The revised bullet also says he established architectural review standards, which the baseline doesn't establish. The parser-unification and macro-debugging accomplishments are documented under the earlier R&D engineer tenure, not the management tenure.

**Question:** Should the recent IC leadership be represented explicitly? How should we distinguish the actual architectural guidance he provided from establishing a formal review process, and keep the chronology correct?

### 3. Netlist readers and writers

Your explanation says these can sound like mundane file I/O plumbing. But the target role explicitly involves designing an integrated environment with first- and third-party tools, APIs, and data formats. Ownership of Design Compiler netlist reader/writer work is direct evidence of experience at tool boundaries and with data interchange. The public résumé says Brad led engineers responsible for them; it doesn't claim he personally implemented all of that infrastructure.

**Question:** Is this really an example of low-value detail for this job, or should it be retained as compact evidence of interoperability and team scope?

### 4. Language consistency and parser unification

The original includes three distinct accomplishments: leading the effort to unify Verilog and SystemVerilog parsers; reworking HDL analysis to better match VCS and resolving semantic differences with the VCS and Formality teams; and later advocating a common synthesis/simulation frontend. The last is not a substitute for the first two. They provide different evidence of hands-on architecture, deep semantic knowledge, and cross-team collaboration.

The posting calls for a shared design environment and bridging knowledge gaps among collaborators. These examples are particularly relevant.

**Question:** Which of these accomplishments should survive separately or be consolidated without losing their distinct evidentiary value?

### 5. Cross-product frontend initiative: ownership and completion

The public résumé says Brad and a colleague proposed integrating the VCS frontend into Design Compiler and Fusion Compiler, helped obtain funding, and that Brad persuaded verification engineers to participate. A colleague led implementation. The goal was VHDL-2008 support and consistent HDL interpretation.

The Google version describes Brad as securing funding to integrate the frontend and establishing language consistency. It risks implying that he personally delivered the implementation or that the intended result was achieved in production. His role in initiating an architecture and rallying other teams is already highly relevant to the job.

**Question:** Can we keep that staff-level signal while distinguishing proposal, coalition building, funding, implementation ownership, and actual deployment status? Is there a reason to remove the VHDL-2008 motivation from this particular example other than reducing its prominence?

### 6. Deployment, customer rollout, and sustainment

I agree that a résumé should not read like a list of maintenance duties. But I disagree with a blanket rule against support, maintenance, or fixing problems. The posting repeatedly emphasizes development **and deployment** of tools and methodology. It also values demonstrated impact on more than 25 developers.

The baseline says Brad resolved customer rollout problems and added regression coverage for the cases they exposed; led Presto-side requirements, integration, and ongoing support for SMS Builder; and helped major customers adopt SystemVerilog in production. Getting an architectural change to work in a real production environment is a meaningful accomplishment, not necessarily a support-role signal.

**Question:** Can we distinguish routine sustainment from difficult production engineering and successful adoption? Which deployment evidence should remain, rather than being replaced by a general claim of reliability?

### 7. Correctness and equivalence claims

The revised résumé says the parameter-evaluation work eliminated synthesis-to-gate mismatch risks to guarantee downstream functional equivalence, with robust handoffs to formal verification and timing closure.

The established fact is that Brad overhauled parameter evaluation to fix incorrect synthesized logic and extend language support, resolved customer rollout issues, and added regression coverage. This does not establish a general guarantee of functional equivalence, elimination of all mismatch risks, or an improvement in timing closure. Equivalence checking remains a distinct signoff process. The separate real-valued-arithmetic accomplishment involved matching support in Formality for a customer migration.

**Question:** Can we agree that fixing a specific class of correctness problems is a strong claim in its own right, and distinguish that from guaranteeing equivalence or downstream results?

### 8. AI-assisted refactoring and regression reliability

The baseline establishes a concrete and unusual accomplishment: Brad initiated two C++20 refactorings of RTL frontend code, defined the architectural changes, directed AI to implement them, and checked behavior with regression tests. Both shipped.

The Google version's description of automated GenAI/LLM workflows refactoring a massive multi-million-line legacy infrastructure into modern C++20 could be understood as modernization of the entire codebase. It also claims zero regression escapes. Passing regressions and shipping two changes do not establish that no defects escaped. The fact that Brad worked on a large industrial codebase should not be confused with the quantity of code he refactored.

The older practice of retaining tests for customer-reported problems is valuable in its own right. It doesn't establish that Brad built a silicon CI/CD or automated regression infrastructure.

**Question:** Can we retain the number of shipped refactorings, Brad's architectural role, the AI implementation, and the regression evidence, while separating unverified claims about scale, automation, productivity, and escaped defects? What additional facts would justify the stronger claims?

### 9. Performance improvements and scope of impact

The public résumé reports an elaboration improvement from days to hours in some cases for a customer using SystemVerilog configurations to configure every instance of a design. The other performance accomplishment is a 4x RTL-reading speedup with DC Explorer settings and 2x with default Design Compiler settings on some problematic customer designs.

The Google version generalizes the first to improved daily iteration across tier-1 customer teams, and the second to high-complexity designs. The summary also generalizes developer iteration benefits across tier-1 teams. The actual performance results are strong without those extrapolations.

**Question:** How should we communicate the impact on iteration speed while preserving the measured conditions, and what evidence would be needed to claim impact across additional teams?

### 10. Modular infrastructure and DFT integration

The baseline says Brad moved intermediate-language infrastructure into a reusable separate library so a new RTL frontend could reuse it. The revised version says it was adopted by next-generation frontends across multiple product lines. That wider adoption is not established.

For SMS Builder, the baseline says Brad led Presto-side requirements, integration, and support, supplying RTL statements and source locations for source editing and built-in self-test insertion. The revised version says he delivered automated RTL AST parsing and source editing; that could imply he owned the actual editing/insertion implementation rather than the Presto-side services.

**Question:** Can we agree to preserve the distinction between enabling reuse and verified adoption, and between Brad's component's contribution and the end-to-end capability? If wider scope is true, let us establish it with Brad.

### 11. Breadth of silicon experience and skills

I agree with making the Cadence place-and-route experience more prominent: the posting explicitly calls for experience in multiple silicon disciplines and working knowledge of both front-end and back-end processes. The public résumé establishes floorplan rule checking and buffer insertion on global nets. The revised wording claims deep expertise in the effect of upstream synthesis decisions on routing congestion and timing closure. That is not established merely by the two physical-design tasks.

Likewise, collaboration with the Formality team is not identical to being a formal verification tool developer, and DFT tooling integration is not identical to designing DFT architectures. The revised skills inventory includes Python, silicon CI/CD, regression automation and timing closure; confirm the depth of direct experience before treating these as core skills. Shell scripting, Python and data structures appear in the target's required-skills list; accurate evidence for those matters more than keyword insertion. The revised résumé also omits explicit Verilog from the skills list, despite its obvious relevance and Brad's documented experience.

I am OK with deemphasizing VHDL for this job. But I would not base the decision on an unverified categorical claim that the employer exclusively uses particular languages, or that VHDL signals a legacy engineer. It is real breadth and may be useful in explaining the common-frontend initiative.

**Question:** What distinctions should we make among deep expertise, working knowledge, collaborative experience and awareness, and which relevant skills can Brad substantiate?

### 12. Seniority, official titles, and awards

I support a Staff-oriented headline and presenting architectural leadership prominently. But descriptive role framing should not be mistaken for an official job title. The public résumé gives the Synopsys roles as Principal R&D Engineer, R&D Manager, and R&D Engineer in SystemVerilog Synthesis. The Google version modifies the titles and describes him as the principal architect behind the frontend. Confirm that characterization and keep the actual titles distinguishable.

The executive summary calls him former co-chair of the IEEE 1800 SystemVerilog Committee; the correct scope is the IEEE 1800 SystemVerilog **Basic Committee**, as the standards section correctly says. Preserve that distinction. The original describes an award for enabling a customer's RTL adoption through virtual-class support in packages; don't infer broader tier-1 impact without confirmation. The specific quarterly award name should also be verified if it is to be used.

**Question:** Can we signal Staff-level scope and architectural ownership confidently while retaining exact historical titles, committee scope, and award facts?

### 13. Evidence of impact on more than 25 developers

The target posting expressly values identifying a needed methodology change, developing a solution and deploying it with impact on more than 25 developers. The revised résumé makes broad impact claims but does not establish that particular qualification with evidence. Several actual accomplishments might meet it, but neither of us should infer a developer count from the fact that a product had major customers.

**Question:** Which accomplishments would you investigate with Brad to establish an honest count or other credible evidence of adoption and organizational reach? How should we handle this qualification if exact numbers are unavailable?

### 14. Selected research: good choices, accurate characterization

I like the four-paper selection for this position, including the agent execution-contract paper. Together they address design exploration and evaluation, AI coding agents and executable C++ RTL, learning in synthesis, and dependable autonomous execution. I also agree with adapting the selection to different employers.

My reservations are factual, not about the selection:

- Do not present a research agenda or proposed experiment as proof of hands-on experimental results. In particular, the C++ RTL paper proposes investigating whether AI coding agents change the economics of executable RTL; the shipped AI-assisted refactorings are separate evidence of actual industrial practice.
- Not all 26 monographs are on AI-assisted EDA and developer productivity. Use an accurate description of the broader research portfolio and verify the count if it is included.
- Check the exact published titles, subtitles, DOI identities and version types before submission. For example, the public homepage previously listed 10.5281/zenodo.22837235 for *Logic Optimization Is Becoming a Learning System*, while the revised résumé lists 10.5281/zenodo.22890942. Those may be different valid identifiers; we need to resolve the difference, not guess. Check the other entries too.
- The descriptions should reflect the actual papers, not assumptions about the employer's compute resources, internal methodologies, or what experiments Brad has already conducted.

**Question:** Can we agree on the boundary between research direction and demonstrated results, and on how to present the publications accurately without losing their relevance?

### 15. Length and layout

The revised PDF is three pages, with a relatively lightly populated final page and a research entry split across pages. I would favor a well-edited two-page version if the relevant evidence fits. But I would not cut strong evidence merely to meet an arbitrary page count. This is a layout and prioritization question for later, after we agree on content principles.

**Question:** Do you agree that the eventual layout should follow the agreed content and avoid awkward page breaks, not drive the factual selection prematurely?

## Requested response

Please answer each numbered item (1–15) in order, even where you agree. For each, state:

- **Agree / Partly agree / Disagree / Need evidence.**
- Your reasoning, including any counterargument.
- The principle you recommend we adopt, or the factual distinction you believe matters.
- If needed, a specific question for Brad to settle the factual issue.

Separate established facts from plausible inferences and employer assumptions. If you have relevant information we have not considered, identify its provenance. Do not invent evidence or defend an edit merely because it sounds impressive. Equally, do not agree with me just to reach consensus. Identify real disagreements.

Finish with a short synthesis of agreed tailoring principles, remaining disagreements, and the facts to establish with Brad. **No résumé rewrite, no file edits, and no alternative draft in this round.** We will iterate on the principles first and agree on a bounded revision afterward.

_End of review — discussion only._
