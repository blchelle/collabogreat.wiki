The ProjectsContainer component is a container component that will hold a collection of the [ProjectCard](https://github.com/blchelle/collabogreat/wiki/ProjectCard-Component) component

## Usage
To use the ProjectsContainer component, you'll need all of the projects in the redux store. After that, you'll need to map over all of the projects and render a [ProjectCard](https://github.com/blchelle/collabogreat/wiki/ProjectCard-Component) component for each project.

### Example Usage
**ProjectsContainer.component.tsx**
```javascript
{projects.map((project) => (
    <Grid item xs={12} md={6} key={project._id}>
        <ProjectCard project={project} />
    </Grid>
))}
```