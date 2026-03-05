# MyKrida Architecture

## Layers
- Presentation: React Native screens + reusable components
- Application: Context providers + service orchestration
- Domain: Typed models in `frontend/types`
- Infrastructure: Express APIs, MongoDB models, JWT middleware

## Backend Pattern
- `routes/`: transport definitions
- `controllers/`: request handlers
- `models/`: schema + persistence
- `middleware/`: auth/error handling
- `utils/`: cross-cutting helpers

## AI Modules
- `ml/pose_estimation`: movement analysis foundations
- `ml/recommendation`: sport/equipment recommendation logic
- `ml/chatbot`: assistant orchestration
