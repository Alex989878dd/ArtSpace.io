<script>
    import Globe from "../lib/Globe.svelte";
    // Store artwork form data
    let artworkTitle = $state("");
    let city = $state("");

    // Store the marker coordinates
    let lat = $state(0);
    let lon = $state(0);

    // Handle artwork form submission
    async function addArtwork() {
        const response = await fetch(
            `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`,
        );

        const data = await response.json();

        // Extract coordinates from the search result
        if (data.results && data.results.length > 0) {
            const latitude = data.results[0].latitude;
            const longitude = data.results[0].longitude;
            // Update the marker position
            lat = latitude;
            lon = longitude;
        } 
        else {
            console.log("City not found");
        }
    }
</script>

<h1>ArtSpace.io</h1>
<p>Explore artworks around the world</p>

<h2>Add Artwork</h2>

<form
    onsubmit={(event) => {
        event.preventDefault();
        addArtwork();
    }}
>
    <label>
        Artwork title:
        <input type="text" bind:value={artworkTitle} required />
    </label>

    <label>
        City:
        <input type="text" bind:value={city} required />
    </label>

    <button type="submit">Add Artwork</button>
</form>

<Globe lat={lat} lon={lon} />
