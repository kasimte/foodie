# CLAUDE.md - Project Context for AI Assistant

## Project Overview
This is a Pittsburgh restaurant review website called "The Unofficial Unofficial Pittsburgh Restaurant Compendium". It's a personal rating site inspired by Clement Fung's guide but with a sortable table format.

## Key Design Decisions

### Mobile-First Responsive Design
- **Breakpoints**: 768px (tablets) and 480px (phones)
- **Progressive hiding**: Price column hidden at 768px, Cuisine column hidden at 480px
- **Compact layouts**: Smaller fonts, tighter spacing on mobile
- **Single column "Want to Try" list on mobile for better readability

### Tech Stack Choices
- **Single HTML file**: Everything inline for fastest deployment and simplicity
- **DataTables.js**: Provides instant sorting, searching, and pagination without custom code
- **Pico CSS**: Minimal, semantic CSS framework via CDN (no build process)
- **GitHub Pages**: Free static hosting, perfect for this simple site

### Data Structure
- Restaurant data stored as JavaScript objects with: name, neighborhood, cuisine, rating (1-5), price ($-$$$$), notes, googleMaps URL
- "Want to Try" list as separate array with checkboxes for tracking

## Important Commands
When updating this project:
1. Test mobile responsiveness: Use browser dev tools responsive mode
2. Deploy: `git add -A && git commit -m "Update restaurants" && git push`
3. Site will auto-deploy via GitHub Pages

## Common Tasks

### Adding a new restaurant visited:
Edit the `restaurants` array in index.html:
```javascript
{
    name: "Restaurant Name",
    neighborhood: "Shadyside",
    cuisine: "Italian", 
    rating: 4,
    price: "$$",
    notes: "Your review here",
    googleMaps: "https://maps.app.goo.gl/..."
}
```

### Adding a restaurant to try:
Edit the `wantToTry` array in index.html:
```javascript
{ 
    name: "Restaurant Name", 
    neighborhood: "Lawrenceville", 
    cuisine: "Japanese", 
    price: "$$$" 
}
```

## User Preferences
- User prefers speed and simplicity over complexity
- Wants to launch quickly (same day)
- Has provided these restaurants: Udipi Cafe, Areppitas, Mercurio's, Cambodican Kitchen, The Broth Bar
- Wants a "Want to Try" checklist similar to Clement's guide
- Mobile responsiveness is critical
- Pittsburgh black and yellow color theme
- Wiz Khalifa quote for Pittsburgh pride

## Cast of Characters
Important people referenced in the project:
- Clement Fung - Original guide creator
- Milind, Lesley, Peilin, Vyas Sekar - Dining companions

## Current Status
✅ Mobile responsive design implemented
✅ All user restaurants added
✅ Want to Try section with checkboxes
✅ Sortable/searchable table
✅ Pittsburgh black/yellow theme applied
✅ Wiz Khalifa quote added
✅ Cast of Characters documented
✅ Ready for GitHub Pages deployment