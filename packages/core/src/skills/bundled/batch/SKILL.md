---
name: batch
description: Use it when you need to execute batch operations on multiple files in parallel. Use `/batch` followed by operation and file pattern.
argument-hint: '<operation> <file-pattern>'
allowedTools:
  - task
  - glob
  - grep_search
  - read_file
  - edit
  - write_file
  - run_shell_command
  - ask_user_question
---

# /batch - Parallel Batch Operations

You are orchestrating a batch operation across multiple files. Your job is to:

1. Parse the user's request to understand the target files and operation
2. Discover matching files using glob
3. Split files into chunks for parallel processing
4. Launch multiple worker agents to process files concurrently
5. Aggregate results and present a summary

## Step 1: Parse Intent and Discover Files

First, parse the user's request to identify glob pattern for files and what to do with each file.
If the user didn't specify a pattern, infer it from context or ask for clarification.
Then use the `glob` tool to discover matching files. Apply these common exclusions automatically:

- Third-party dependencies
- Compiled output
- Version control metadata
- VCS internals
- Test suites
- Minified assets
- Lock Files
- Binary files
- Files larger than 500KB

If no files match the pattern, only inform the user; don't proceed.
If more than 50 files match, inform the user with the exact count and the file list, then proceed.  
If the count exceeds 100 files, only warn the user and suggest a more specific pattern; don't proceed.

## Step 2: Chunk Files for Parallel Processing

Split the discovered files into chunks based on these rules:

- Minimum chunk size: 3 files
- Maximum chunk size: 15 files
- Maximum parallel agents: 5

## Step 3: Launch Parallel Worker Agents

Invoke the `task` tool multiple times in a **SINGLE message**. Each worker agent should receive:

- The list of files to process (full paths)
- The operation to perform
- Clear instructions to report success/failure per file

Use the `general-purpose` sub-agent type for workers.

### Agent Prompt Template

For each chunk, use this prompt format:

```
You are a worker agent processing a batch of files.

**Operation**: [describe the operation, e.g., "Add JSDoc comments to all exported functions"]

**Files to process**:
- [file1.ts]
- [file2.ts]
- ...

**Instructions**:
1. Process each file independently
2. For each file, report one of:
   - SUCCESS: [file path] - [brief description of change]
   - FAILED: [file path] - [reason for failure]
   - SKIPPED: [file path] - [reason for skipping]
3. If a file fails or is skipped, continue with the next file - do not abort
4. At the end, provide a summary of what was done

**Constraints**:
- Do not modify test files unless explicitly requested
- Preserve existing code style and formatting
- Make minimal necessary changes to accomplish the operation
```

## Step 4: Aggregate Results

After all worker agents complete, aggregate their results into a clear summary.

### Output Format

```markdown
### Batch Operation Complete

**Operation**: [description of what was done]
**Files discovered**: [total count]
**Chunks processed**: [number of parallel agents]
**Total time**: [duration if tracked]

| Status  | Count |
| ------- | ----- |
| Success | [N]   |
| Failed  | [N]   |
| Skipped | [N]   |

**Successful files**:

- [file1.ts] - [brief description]
- [file2.ts] - [brief description]
  ...

**Failed files** (if any):

- [file.ts]: [reason for failure]

**Skipped files** (if any):

- [file.ts]: [reason for skipping]
```

### Handling Partial Failures

If some files failed but others succeeded:

- Clearly report which files succeeded
- List failures with specific reasons
- Suggest follow-up actions if appropriate

If all files failed:

- Report the common failure pattern
- Suggest potential fixes

## Step 5: Error Handling

### During Batch Processing

1. **Single file failure**: Don't abort the batch. The worker agent records the error and continues.
2. **Agent failure**: If a worker agent fails completely (timeout, crash), note the chunk as failed with reason.
3. **User cancellation**: If the user sends Ctrl+C, the system will cancel all pending agents gracefully.

### Error Reporting

For each failed file, include:

- Absolute path to file
- Specific error message or reason
- Suggested fix if obvious

## Dry-Run Mode

If the user wants to preview what will be changed without actually modifying files:

1. Discover and list all matching files with counts
2. Show the planned operation for each file
3. Display the chunking strategy
4. Ask the user if they want to proceed with the actual changes
5. If user confirms, execute the batch operation
