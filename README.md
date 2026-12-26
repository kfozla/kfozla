![Yusuf Eren Gökdağ · Full-Stack Engineer](./assets/profile.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/yusuf-g%C3%B6kda%C4%9F/"><strong>LinkedIn</strong></a>
  &nbsp; · &nbsp;
  <a href="mailto:yusufgokdag0726@gmail.com"><strong>Email me</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/kfozla?tab=repositories"><strong>All repositories</strong></a>
</p>

I’m Yusuf, a computer engineer based in Türkiye. I work across **ASP.NET Core and React**, from the database queries that find an available villa to the calendar an agent uses to book it.

## Nastaria

I’m building **Nastaria** for villa rental agencies. An agent can pick up a WhatsApp inquiry, check dates, and send a shortlist of available villas in one link. Once the guest books, the team can track its commission and issue an invoice.

### [Nastaria · Management Panel](https://github.com/kfozla/Nastaria)

I built a calendar for managing rates and blocked dates, a shared inbox for WhatsApp and Instagram, and an AI assistant that turns a listing URL into an editable draft. Agents can review prices and dates before saving them.

[Explore the usage dashboard](https://github.com/kfozla/Nastaria/blob/main/src/components/ai-satis/AiCosts.js) · Next.js · React · Tailwind CSS · TanStack Query

### [Nastaria · Rental API](https://github.com/kfozla/api-kiralama)

The API syncs iCal calendars, sends SMS through Netgsm, and issues electronic invoices through NES. I also built a shared budget for the AI assistants. Each request reserves its estimated cost up front so parallel requests can’t spend the same remaining balance.

[Explore the usage meter](https://github.com/kfozla/api-kiralama/blob/main/Services/YapayZeka/AiSayac.cs) · ASP.NET Core · EF Core · MySQL · SignalR · AWS

## More projects

### [Java HTTP Server](https://github.com/kfozla/Java_HTTP_Server)

I built an HTTP server with Java sockets to explore how a browser request becomes a response. A worker thread handles each connection, parses the request, and serves a file with its content type. I wrote JUnit tests for the parser and file handling.

[Explore the request parser](https://github.com/kfozla/Java_HTTP_Server/blob/main/src/main/java/com/kfozla/http/HttpParser.java) · Java 21 · Maven · JUnit

### [React Audio Player](https://github.com/kfozla/React-Audio-Player)

A podcast player that fetches episodes through GraphQL. The episode list and playback controls share one audio element. React Context and a reducer keep the active episode, playback position, and mute state in sync.

[Explore the audio provider](https://github.com/kfozla/React-Audio-Player/blob/main/src/provider/AudioProvider.jsx) · React · Vite · GraphQL · TanStack Query

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages | C#, Java, TypeScript, JavaScript, C++, Python |
| Web | React, Next.js, Tailwind CSS, ASP.NET Core, Spring Boot, Node.js |
| Data | MySQL, PostgreSQL, SQL Server, Entity Framework Core |
| Infrastructure | AWS EC2, RDS, S3, Docker, GitHub Actions, Vercel |
| Testing & automation | Playwright, JUnit |
| Game development | Unity, C# |
