# Goals of this Project
- Set up fresh fork of Augur
- Set up dev environment
- Get familiar with the contribution guidelines and pipeline
- Browse issues
- Select a few to dive into
- Brainstorm potential fixes
- Comment on issue
- Implement fix(es)
- Test changes
- Submit merge request

# ERD
## Front End Builds:
- Vue components
- Insight Modules
- Responsive graphs
- Vega graphing library
- Responsive UI
- Opening dev tools breaks UI
- So does resizing window
- Style disabling compare button based on state
- same repo ( / repo group )

## Back End Builds:
- Workers
- Possibly github and facade workers for issue 386
- API endpoints ???
- Issue 387
- Dumping csv or json to check if metrics exist

# Deliverables
- Refined responsive UI
    - Vue component files ???
        - Resizable
        - Sleek graph integration
        - Components have their own space
- API error handling streamlined
    - Typescript and Python worker files that interface with the API
    - Changes manifested in the Front-end UI
        - Safer and sleeker functionality