# Projects and Knowledge Bases

## Learning Objectives

- Use projects (Claude Projects, ChatGPT Projects, Gemini Gems with files, NotebookLM notebooks) to give persistent context to related chats.
- Organize knowledge files for retrieval quality.
- Understand when project knowledge is in-context vs. retrieved.

## Theory

### What a Project Provides

- **Project instructions:** a system prompt for every chat in the project.
- **Knowledge files:** documents available to every chat.
- **Shared history:** a workspace grouping related conversations.

### In-Context vs. Retrieved Knowledge

When the project knowledge is small, it is typically placed **directly in the context**. When it exceeds a threshold, products switch to **retrieval (RAG)**, pulling only the relevant chunks per question. This changes behavior: with retrieval, the model might not "see" a fact that is phrased differently from your question. Design your files with that in mind.

### Organizing Knowledge Files

1. **Prefer text formats** (Markdown, plain text) over scanned PDFs.
2. **One topic per file** with descriptive file names (`module-04-attention-notes.md`).
3. **Headings and summaries** at the top of each file help retrieval.
4. **Remove duplicates and outdated versions**, since conflicting files confuse the model.
5. **Include a README/index file** describing what's in the project.
6. **Refresh** the files when the source changes.

### Project Ideas for This Course

- **"Harness Engineering Course" project:** instructions = your tutor system prompt (Module 7.03); knowledge = your learning log, module notes, key papers.
- **"Code review" project:** your team's style guide, architecture docs, and review checklist.
- **"Job search" project:** your CV, project descriptions, and target job postings.

## Practice

### 🧪 Lab 1: Course Tutor Project

Create a Claude Project for this course. Add project instructions and 5–10 knowledge files (your notes, selected READMEs from this repository, key papers). Ask 10 questions that require information from specific files, and check whether the answers use them correctly.

### 🧪 Lab 2: Same Knowledge, Different Tools

Load the same files into a NotebookLM notebook and a ChatGPT Project or Gem (free tiers where available). Compare grounding, citations, and answer quality on the same 10 questions.

## Key Takeaways

- Projects bundle instructions + knowledge + chats for recurring work.
- Large knowledge bases switch from in-context to retrieval, so structure files for retrievability.
- Clean, well-named, deduplicated text files work best.

## References

- Claude Help Center: *What are Projects?* and *Retrieval augmented generation (RAG) for Projects*.
- OpenAI Help: *Projects in ChatGPT*.
- NotebookLM Help Center.
