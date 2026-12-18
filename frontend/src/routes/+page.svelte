<script>
    import Globe from "../lib/Globe.svelte";
    // Store artwork form data
    let artworkTitle = $state("");
    let city = $state("");
    // Handle artwork form submission
    function addArtwork() {
        console.log(artworkTitle, city);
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

<Globe lat={0} lon={0} />
