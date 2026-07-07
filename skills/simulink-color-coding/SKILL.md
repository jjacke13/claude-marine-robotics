---
name: simulink-color-coding
description: Color-code Simulink blocks by role (sources / processing / decision / sinks) using a consistent palette via set_param BackgroundColor, so a model reads at a glance. Use whenever building, editing, or tidying a set of Simulink blocks.
---

# Simulink Block Color-Coding

After building or tidying a set of Simulink blocks, color them by **role** so the structure is understandable at a glance. Apply this automatically — the user has confirmed the convention (no tweaks needed) and values it for models built for them.

## Palette (role → BackgroundColor)

| Role | Color | Example BlockTypes |
|---|---|---|
| **Sources / inputs** | `green` | `Sin`, `Constant`, `Ramp`, `SignalEditor`, `FromWorkspace`, `Inport`, `Step` |
| **Processing / math / filters** | `lightBlue` | `Gain`, `Abs`, `Sum`, `Product`, `UnitDelay`, `Integrator`, `MATLABFunction`, `TransferFcn` |
| **Logic / decision** | `orange` | `CompareToConstant`, `Logic`, `Switch`, `RelationalOperator`, `MultiPortSwitch` |
| **Sinks / outputs** | `gray` | `Scope`, `Display`, `ToWorkspace`, `Outport`, `SignalAssessment` |
| **Highlight a key block** | `yellow` | anything worth calling out |

Valid named colors: `black white red green blue cyan magenta yellow gray lightBlue orange darkGreen`. Custom: `'[r g b]'` (values 0–1).

## Apply
Per block: `set_param(blockPath, 'BackgroundColor', color)`.

### Drop-in: color a whole model by role
```matlab
function colorByRole(m)
  src   = {'Sin','Constant','Ramp','SignalEditor','FromWorkspace','Inport','Step'};
  proc  = {'Gain','Abs','Sum','Product','UnitDelay','Integrator','DiscreteIntegrator','MATLABFunction','TransferFcn'};
  logic = {'CompareToConstant','Logic','Switch','RelationalOperator','MultiPortSwitch'};
  sink  = {'Scope','Display','ToWorkspace','Outport','SignalAssessment','MATLABModelCheck'};
  for b = find_system(m,'SearchDepth',1,'Type','Block')'
    bt = get_param(b{1},'BlockType');
    if     any(strcmp(bt,src)),   c='green';
    elseif any(strcmp(bt,proc)),  c='lightBlue';
    elseif any(strcmp(bt,logic)), c='orange';
    elseif any(strcmp(bt,sink)),  c='gray';
    else,  continue
    end
    set_param(b{1},'BackgroundColor',c);
  end
end
```

## Notes
- One color per role; keep it consistent across a model.
- Unknown/unmapped BlockTypes: leave default, or use judgment.
- Subsystems: color by what they do (controller = orange, plant model = lightBlue, etc.).
- The block's `BackgroundColor` fill is independent of the sample-time *overlay* (which colors borders) — they can coexist.
