The ProjectCard component displays all the highlight information for any project (Title, Description, Image). It also provides action buttons that the user can click to be redirected to the project hub or to the project board

## Usage
The ProjectCard component was intended to be used inside the ProjectsContainer component. The ProjectsContainer components will iterate over all the user's projects and create a card for each of them. Simply embed the ProjectCard component in the project mapping function on the ProjectsContainer component with all the props that it requires. 

### Example Usage
**ProjectsContainer.component.tsx**
```javascript
{projects.map((project) => (
    <Grid item xs={12} md={6} key={project._id}>
        <ProjectCard project={project} />
    </Grid>
))}
```

## Mockup
The ProjectCard Component will appear the same on all screen sizes<br/><br/>
![ProjectCard-All](https://user-images.githubusercontent.com/39068407/93686581-63753f00-fa74-11ea-8672-d4d96084577f.png)