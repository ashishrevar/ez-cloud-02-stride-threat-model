# 02  -  Cloud architecture, trust boundaries and multi-hop STRIDE

**Level:** Easy · **Time:** 40 minutes

Inspect `samples/architecture.yaml` showing subnets, trust boundaries, unauthenticated internal services, and IAM identities.

## Part 1: Hands-On Tasks (Submit on EZ Learn)

*The numbered questions for this lab are on its EZ Learn lab page (learn.epochzero.net/games/lab). Work from the files in this folder and type your answers there.*

## Part 2: Classroom Mitigation Design
Draw the component diagram (Mermaid/SVG) marking `tb-1..tb-4`, enforce mTLS/HMAC auth on `internal-webhook`, scope `iam:PassRole` with `iam:PassedToService`, and enable bucket versioning + Object Lock on `object-store`.
