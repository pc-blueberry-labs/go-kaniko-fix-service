# Go Kaniko Fix Service

Go service with intentional Kaniko usage (security violation) for TC-010 test case.

## Issue

Pipeline uses Kaniko instead of BuildKit - violates Planton security policy.

## Test Case

TC-010: Fix Wrong Image Builder (Kaniko to BuildKit)

The agent should:
1. Detect Kaniko usage
2. Replace with BuildKit from Tekton Hub
3. Create PR with fix
