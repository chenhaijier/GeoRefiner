# GeoRefiner

GeoRefiner is a geometry-conditioned, plug-and-play action refinement framework for vision-language-action models.

A base VLA can often predict an action trajectory with the correct task intent, while small errors in position, orientation, or contact may still lead to failures during fine-grained manipulation. GeoRefiner works downstream of the base policy and refines its nominal action trajectory using geometric information extracted from RGB observations.

Instead of modifying or retraining the VLA backbone, GeoRefiner predicts bounded residual corrections through an independent refinement module. This design allows the refiner to be combined with different VLA policies and adapted to different robot systems with lightweight benchmark-specific interfaces.

## Setup

```bash
cd XPolicyLab/policy/GeoRefiner
bash install.sh
conda activate XVLA
```

Download the required checkpoints:

```bash
bash download_checkpoint.sh
```

## Evaluation

```bash
bash eval.sh \
  RoboDojo <task_name> RoboDojo-sim-arx_x5-ee-0 \
  arx_x5 ee 0 \
  <policy_gpu_id> <env_gpu_id> XVLA RoboDojo
```

Example:

```bash
bash eval.sh \
  RoboDojo insert_key RoboDojo-sim-arx_x5-ee-0 \
  arx_x5 ee 0 0 0 XVLA RoboDojo
```

For a quick debug run:

```bash
EVAL_ENV_TYPE=debug bash eval.sh \
  RoboDojo insert_key RoboDojo-sim-arx_x5-ee-0 \
  arx_x5 ee 0 0 0 XVLA RoboDojo
```
