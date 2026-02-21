<script module>
  export type CircleNode = Node<{}>;
</script>

<script lang="ts">
  import { type NodeProps, Handle, type Node, Position } from "@xyflow/svelte";

  let { positionAbsoluteX, positionAbsoluteY }: NodeProps = $props();

  let rot = $state(0);
  let arms = $state([
    { id: 1, angle: 0 } // Neumorphic colors are usually close to the BG
  ]);
</script>

<div>
  <div 
    style:width="30px" 
    style:height="30px"
    class="rounded-2xl grid h-screen place-items-center neumorphic-node-raised overflow-hidden bg-background-light">
    <div
      style:width="12px"
      style:height="12px"
      class="z-0 absolute  overflow-hidden">
    </div>
    <div
      style:width="10px"
      style:height="10px"
      class="rounded-xl  z-0">
      
    </div>
    <div
      style:width="10px"
      style:height="10px"
      class="absolute rounded-xl neumorphic-node-well z-2">
      
    </div>
  </div>
  <div
    style:width="0px"
    style:height="0px"
    style:top="-8px"
    style:left="-8px"
    class="-z-1 absolute border-23 border-neumorphic-bg rounded-4xl">
  </div>
</div>

<!--Handle type="source" position={Position.Left} />
<Handle type="target" position={Position.Right} /-->
