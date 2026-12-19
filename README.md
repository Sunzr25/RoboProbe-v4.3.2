# RoboProbe-v4.3.2

Two-layer LIBERO evaluation release with Force Layer v3.3, a grasp-time material latch and optional prompt memory or slow TTT-LoRA. The five configurations are A, B, B+, D-Prompt and D-LoRA.

- [Release summary and limitations](RELEASE_V4_3_2_SUMMARY.md)
- [Deployment and evaluation](DEPLOY.md)
- [Migration archive](release_v4_3_2.tar.gz) and [checksums](SHA256SUMS)
- [Offline gate results](GATE_RESULTS.json) and [locked inputs](RELEASE_V4_3_2_MANIFEST.json)

## Verify offline

```bash
sha256sum -c SHA256SUMS
python -B launch.py verify
```

The release passed 51 offline checks, including a second pass after extraction. No H200 measurements or new online evaluation episodes are claimed. External runtimes, model weights and LIBERO assets are required for live use. See the deployment guide for details.
