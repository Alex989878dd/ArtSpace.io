# ArtSpace.io — S2c Technical Architecture

## 1. Purpose, Function and Audience

ArtSpace.io is a social platform for artists and art enthusiasts. It aims to help artists who do not have their own website or want to share their artwork with a wider audience.

Viewers can explore artworks through an interactive 3D globe, discovering where they were created or the locations that inspired them. They can also save artworks to their favourites and contact artists through social media links provided on their profiles.

## 2. Technology Stack and Application Architecture

- **Frontend:** SvelteKit.
- **Backend:** Express.js with a REST API.
- **Database:** MongoDB and Mongoose.
- **Hosting:** Vercel for the frontend and Railway for the backend.
- **3D globe:** library to be researched and tested.
- **Image storage:** solution to be explored.

I plan to use the technology stack introduced during the Creative Web module as a starting point. Further research and experiments will help me evaluate whether these technologies meet the needs of my application.

## 3. UI/UX Design Considerations

The main interface will focus on an interactive 3D globe with a minimal and intuitive layout. Users will be able to rotate and zoom in on the globe and select markers to discover artworks.

The landing page will remain simple and lightweight, while the interactive globe will be available after logging in.

The interface will be designed to avoid visual clutter and make navigation easy. An optional gallery side panel could be introduced in the future.

## 4. Major Features and MVP

### Minimum Viable Product (MVP)

- User registration and login.
- Artist and viewer profiles.
- Artwork publishing with descriptions and geographical coordinates.
- Interactive 3D globe with artwork markers.
- Individual artwork pages.
- Saving artworks to favourites.

### Additional Features

- Artwork filtering.
- Comments on artworks.
- Heatmap of popular locations.
- Marker clustering when zooming out.
- Expandable gallery side panel.

## 5. Anticipated Challenges and Technical Obstacles

- Implementing artwork filtering based on different types of data, such as artist, year and genre.
- Creating smooth and intuitive navigation around the 3D globe.
- Ensuring user data security while providing a convenient authentication process.
- Maintaining good performance as the number of users and published artworks increases.
- Finding an effective way to display multiple artworks associated with the same geographical location without overlapping markers or overcrowding the globe.

## 6. Experiments Undertaken with Techniques and APIs

I have not conducted any practical technical experiments for ArtSpace.io yet. My first experiment will focus on creating a 3D globe, displaying markers based on geographical coordinates and testing rotation and zoom controls using p5.js.

## 7. Learning Points from Independent Study

Through my research of Earth Nullschool, I learned how colours can be used to communicate data visually. Warm colours can represent higher values or concentrations, while cool colours can represent lower values. This could be useful for visualising the concentration of artworks in different geographical locations.

I also explored how interactive globe navigation and a minimal interface can help users explore complex geographical data.
