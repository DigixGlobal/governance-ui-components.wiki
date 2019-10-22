# Testing and Scripts

Automation scripts can be found in
[dao-test-automation](https://github.com/DigixGlobal/dao-test-automation).

### Change the timer for proposal stages

You can change the timer for different phases of the proposal lifecycle if you
want to shorten or lengthen them for testing purposes. To do so, change the
values (set in seconds) in the
[.env](https://github.com/DigixGlobal/dao-contracts/blob/dev/.env) file and
re-compile the contracts.

### Teleport to the next phase

To fast-forward to the next phase, you can run any of the following scripts in `dao-contracts`.

```bash
npm run teleport:locking_phase
```

```bash
npm run teleport:main_phase
```
