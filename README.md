# flashml-competition

The FlashML competition demo workload: checkpointed training whose model is
then evaluated inside an Alibaba FC Agent Sandbox that hibernates while it
waits (execute -> hibernate -> wake -> continue). Branch `train` is the
training job. Files are tested copies of the control-plane repo's
e2e/competition/ directory.
