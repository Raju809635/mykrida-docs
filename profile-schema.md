# Profile Schema

- userId: string
- fullName: string
- location: string
- sports: string[]
- bio: string
- achievements: { title, date, issuer }[]
- certificates: { name, url, issuedAt }[]
- stats: { matches, wins, medals }
- visibility: public | private
