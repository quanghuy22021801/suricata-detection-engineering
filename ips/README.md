# IPS and rollback | Historical result

The supplied report states that phase 18–19 tested tap → IPS with ICMP drop SID 9000090, then rolled back to tap. The supplied screenshots do not contain the before/drop/rollback sequence. The official four case studies use tap; do not interpret an `allowed` IDS alert as a successful prevention test.

**Status: reported, not independently verified in this package.** A future acceptance run would preserve before/during/after connectivity, matching EVE drop action, both interface captures, and rollback verification in the same run window. The active IDS rule excerpt deliberately excludes the drop signature.

[Sensor baseline](../baseline/README.md)
