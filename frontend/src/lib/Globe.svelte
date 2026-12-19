<script>
    import { onMount } from "svelte";
    import p5 from "p5";

    /** @type {HTMLDivElement} */
    let container;
    // Receive artwork data from the parent component
    /** @type {{artworks: {title: string, city: string, lat: number, lon: number}[]}} */
    let { artworks } = $props();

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

                // Display a marker for each artwork
                for (let artwork of artworks) {
                    p.push();

                    // Convert geographical coordinates to 3D coordinates
                    let theta = p.radians(artwork.lat);
                    let phi = p.radians(artwork.lon) + p.PI;

                    let x = 200 * p.cos(theta) * p.cos(phi);
                    let y = -200 * p.sin(theta);
                    let z = -200 * p.cos(theta) * p.sin(phi);

                    p.translate(x, y, z);
                    p.fill(255, 0, 0);
                    p.sphere(5);

                    p.pop();
                }
            };
        }, container);

        // Remove the sketch when leaving the page
        return () => sketch.remove();
    });
</script>

<div bind:this={container}></div>
