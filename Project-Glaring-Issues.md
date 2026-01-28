### Authentication & Setup

- Successfully fixed authentication issues by ensuring .env files were properly configured in both backend and frontend
- Supabase integration is working well for login functionality

### UI/UX Issues

- White bars appearing on both sides of the homepage need to be fixed from a sizing perspective
- Export and save project buttons on top of homepage are not contextually relevant and should be relocated
- Navigation bar is missing for accessing settings
- Profile dropdown UI needs improvement - stays visible when clicking away unless clicking back on profile
- Logo in top left corner should link back to home
- Profile button UI needs to be larger and more prominent

### Workspace Management

- Workspace creation works but has limitations:
    - No character restrictions on workspace names
    - Should add workspace description field during creation
    - Should include team member sharing options during setup
    - Cannot create workspaces with duplicate names (which is correct behavior)
    - Should add visual indicator for new workspaces
    - Need to determine if there should be a limit on number of workspaces

### Component Functionality

- Successfully added components (Lambda, API Gateway, RDS database) with connections
- Arrow directions need to be verified for correctness
- Components should be organized by cloud provider (AWS, GCP, Azure) rather than just features
- RDS database only has two instance types - needs more support
- EC2 instance specs cannot be changed, but should be customizable
- Need ability to add custom/new components not yet supported by the platform

### Cost Calculation

- Total cost displayed as $370 initially, API Gateway showing $3.50
- Need to verify where cost numbers are coming from
- Cost recalculates every time, which could cause performance issues with many concurrent users hitting the server
- Should implement local formula calculations instead of server-side to improve performance
- Should set minimum values (e.g., API requests cannot be zero)
- Monthly costs display even without connections, which is correct behavior

### AI Assistant

- Currently not functional with only default responses
- Chat history does not save
- Icon needs improvement

### Component Details & Descriptions

- Component descriptions exist but should include explanation of what the component does for the user, not just technical description
- Should add component category and provider information

### Map & Navigation

- Minimap in corner has limited utility for larger designs - only shows overall structure, not specific component details
- Dragging behavior works within workspace
- Resizing functionality works well

### Missing Features

- Sticky note feature needs to be added
- Arrow health states (red/yellow/green) should indicate capacity and health status
- Hovering over arrows should show why the connection is healthy or problematic

### Saving & Export Issues

- Critical issue: Save project functionality is not working properly - workspace state does not persist after saving
- Should implement autosave capability
- Export feature is not currently functional
- Despite save issues, login persistence works (data remains after sign out and back in)

### Search Functionality

- Search component has accuracy issues (typing "F" returns unrelated results like API Gateway and S3 Bucket)

### Future Enhancements

- Consider implementing an SDK for developers who want to use the platform
- Add generated summary/description tab for workspaces
- Work on Notion wiki migration

### Action Items

- [ ]  Fix white bar sizing issues on homepage
- [ ]  Add navigation bar for settings access
- [ ]  Remove or relocate export/save buttons from homepage
- [ ]  Improve profile dropdown UI behavior
- [ ]  Add workspace description field to creation flow
- [ ]  Add team member sharing capability during workspace setup
- [ ]  Implement multi-cloud provider organization (AWS, GCP, Azure)
- [ ]  Verify and fix arrow directions
- [ ]  Fix AI assistant functionality and enable chat saving
- [ ]  Investigate and document cost calculation sources
- [ ]  Implement local cost calculation formulas
- [ ]  Add component descriptions explaining user value
- [ ]  Add more instance type support for components
- [ ]  Set minimum values for inputs (e.g., API requests)
- [ ]  Improve minimap functionality
- [ ]  Add sticky note feature
- [ ]  Implement arrow health states with hover explanations
- [ ]  **CRITICAL: Fix save project functionality**
- [ ]  Implement autosave capability
- [ ]  Fix export feature
- [ ]  Make logo clickable to return home
- [ ]  Improve profile button UI
- [ ]  Fix search component accuracy
- [ ]  Add ability to customize EC2 instance specs
- [ ]  Implement SDK for developers
- [ ]