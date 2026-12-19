# 100K 3D 模型开源随便用，而且它是用代码实现！

> Source: https://mp.weixin.qq.com/s/Pv9JAP4l-JukG1C_3xnb7w (WeChat article by 一页科学课)
> Collected: 2026-12-19
> Published: 2026-11-10

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- Sandflow open-sourced the Python library sand3d (https://github.com/Sandflow-ai/sand3d): short programs describe a 3D object's shape, parts and motion relations so people and LLMs can read and edit them.
- Framing: to change a generated mesh (e.g. make a washing machine door bigger), an AI must first work out which faces are the door; with a modelling program it can find the named part and its dimensions in code, edit and rebuild.
- Built on Blender's bpy; operations include profiles, extrusion, holes, chamfers, combining parts and defining joints.
- Example task: a rectangular mounting bracket 80 毫米 wide, 40 毫米 deep, 6 毫米 thick, with two mounting holes, exported as GLB.
- Caveat stated by the article: sand3d is a modelling library, not a one-sentence AI modelling service; language understanding, code writing and running need a separate model or agent, and results need human checking.
- Token claim: on sand3d's own test of 30 个 CAD parts, the median ratio of LLM-written Blender Python tokens to sand3d tokens was 4.0 倍; code only, o200k_base tokenizer. The article notes only 9 of the 30 Blender Python results produced a correct part, so treat it as a direction, not a general result.
- Datasets: sources listed include Objaverse, CAD, Articraft, NVIDIA SimReady and AutoMate; the original post claimed over 10 万 open 3D objects — the article says this number comes from that post and each dataset should be checked separately.
- Exports: GLB, URDF, USDA, OBJ and STL; jointed objects must be checked in the target software.
- Install: `pip install sand3d`; depends on bpy, so check Python version and OS compatibility first.
- Advice: start with a simple object with explicit dimensions before complex assemblies.
