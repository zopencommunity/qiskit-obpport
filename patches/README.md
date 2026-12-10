# qiskit-obpport patches

## import-fix.patch
Redirects the qiskit-ibm-runtime noise-learner import to the current
module path (`qiskit_ibm_runtime.results.noise_learner` instead of the
removed `qiskit_ibm_runtime.utils.noise_learner_result`) — needed with
runtime >= 0.52.

## Notes
The check phase exercises the addon's core algorithm (see buildenv's
zopen_python_test). All heavy dependencies (qiskit, rustworkx, orjson,
samplomatic, qiskit-aer, qiskit-ibm-runtime, qiskit-mitigation) are
z/OS-native wheels; numpy/scipy/pandas come from the zopen wheel index.

Buildenv test payloads use script files (not inline `python -c`):
string literals in inline payloads do not survive the tagged sourcing +
shell quoting layers on z/OS.
