<script>
    import { onMount } from 'svelte';
    import p5 from 'p5';

    let container;

    // Start the sketch when the component loads
    onMount(() => {
        const sketch = new p5((p) => {
            p.setup = () => {
                // Create a 3D canvas
                p.createCanvas(1000, 600, p.WEBGL);
            };

            p.draw = () => {
                p.background(30);

                // Control the camera with the mouse
                p.orbitControl();

                p.lights();
                p.noStroke();
                p.sphere(200);
            };
        }, container);

        // Remove the sketch when leaving the page
        return () => sketch.remove();
    });
</script>

<div bind:this={container}></div>