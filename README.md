<div align="center">

<img src="./assets/banner.svg" alt="K07_K0mp07 — Site Reliability Engineer / Go" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=900&amp;color=00ADD8&amp;center=true&amp;vCenter=true&amp;width=760&amp;height=50&amp;lines=Site+Reliability+Engineer+%7C+Go+%7C+Linux+%7C+Kubernetes;Keeping+prod+alive+and+calm+since+day+one;99.999%25+uptime+%E2%80%94+at+least+in+the+resume;go+build+%26%26+systemctl+restart+life;LARP+MODE%3A+ON" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Role-SRE-0d1117?style=for-the-badge&amp;logo=linux&amp;logoColor=FCC624" alt="Role: SRE" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/On--call-24%2F7-06AC38?style=for-the-badge&amp;logo=pagerduty&amp;logoColor=white" alt="On-call 24/7" />
  <img src="https://img.shields.io/badge/LARP_MODE-ON-3fb950?style=for-the-badge&amp;logo=windows-terminal&amp;logoColor=white" alt="LARP mode: ON" />
</p>

</div>

---

## 🧑‍💻 Кто я

```go
package main

import "fmt"

type Engineer struct {
	Name       string
	Role       string
	Language   string
	Focus      []string
	OnCall     bool
	Uptime     string
	Superpower string
}

func main() {
	me := Engineer{
		Name:       "K07_K0mp07",
		Role:       "Site Reliability Engineer",
		Language:   "Go",
		Focus:      []string{"SLO/SLI", "Observability", "Kubernetes", "Linux", "IaC", "CI/CD"},
		OnCall:     true, // не баг, а образ жизни
		Uptime:     "99.999%",
		Superpower: "находить причину за 5 минут после «а оно работало вчера»",
	}

	fmt.Printf("%s — %s. Пишу на %s, дежурю на %s 🐹\n", me.Name, me.Role, me.Language, "Linux")
}
```

- 🐹 Пишу на **Go**: сервисы, CLI-утилиты, экспортеры метрик и всё, что помогает спать спокойно
- 🛡️ Верю в **SLO**, а не в «вроде работает»: если не измеряется — значит, не существует
- 📈 Строю наблюдаемость: **Prometheus + Grafana + алерты**, которые будят только по делу
- ☸️ Живу в **Linux** и **Kubernetes**, автоматизирую всё, что можно автоматизировать дважды
- 🧯 Аварии: без паники, по runbook, с postmortem без поиска виноватых
- 🌱 Учусь каждый день и помню главное правило SRE: `kubectl delete pod` лечит 80% проблем

---

## ⚙️ Стек

<div align="center">

**Язык и ядро**

<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&amp;logo=linux&amp;logoColor=black" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" />

**Инфраструктура и оркестрация**

<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&amp;logo=kubernetes&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&amp;logo=helm&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&amp;logo=terraform&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&amp;logo=ansible&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&amp;logo=nginx&amp;logoColor=white" />

**Наблюдаемость**

<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&amp;logo=prometheus&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&amp;logo=grafana&amp;logoColor=white" />
<img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&amp;logo=opentelemetry&amp;logoColor=white" />

**Данные**

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&amp;logo=redis&amp;logoColor=white" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" />

**Доставка кода**

<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white" />
<img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&amp;logo=gitlab&amp;logoColor=white" />

</div>

---

## 🖥 Дежурный терминал

```console
k07@prod:~$ systemctl status sre.service
● sre.service — Site Reliability Engineer
     Loaded: loaded (/etc/systemd/system/sre.service; enabled)
     Active: active (running) since day one
   Main PID: 1337 (go)
      Tasks: 42 (limit: 9001)
     Memory: достаточно
        CPU: сколько нужно
     CGroup: /system.slice/sre.service
             ├─ go run ./cmd/sre
             ├─ prometheus --config.file=alerts.yml
             ├─ grafana-server
             └─ coffee.service (always active)
```

### 🎯 SLO (Service Level Objectives)

| SLI | SLO | Текущее значение |
| --- | --- | --- |
| Доступность продакшена | 99.9% | 🟢 99.999% |
| Реакция на алерт | < 5 минут | 🟢 2 минуты |
| «А оно работало вчера» | 0 раз в неделю | 🟡 1 раз (легенда гласит, что это DNS) |
| Postmortem без виноватых | 100% | 🟢 100% |
| Кофе в крови | > 0.5 промилле | 🟢 стабильно |

---

## 📊 Телеметрия

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=KotKompot0&amp;show_icons=true&amp;include_all_commits=true&amp;count_private=true&amp;hide_border=true&amp;theme=tokyonight&amp;bg_color=0D1117&amp;title_color=00ADD8&amp;icon_color=00ADD8&amp;text_color=C9D1D9" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KotKompot0&amp;layout=compact&amp;langs_count=8&amp;hide_border=true&amp;theme=tokyonight&amp;bg_color=0D1117&amp;title_color=00ADD8&amp;text_color=C9D1D9" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=KotKompot0&amp;hide_border=true&amp;theme=tokyonight&amp;background=0D1117&amp;ring=00ADD8&amp;fire=00ADD8&amp;currStreakLabel=00ADD8&amp;sideLabels=00ADD8&amp;dates=8B949E" alt="GitHub streak" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=KotKompot0&amp;theme=github_dark" alt="Profile details" width="95%" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=KotKompot0&amp;theme=github_dark&amp;utcOffset=3" alt="Productive time" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=KotKompot0&amp;theme=github_dark" alt="Most commit language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=KotKompot0&amp;theme=github_dark" alt="Repos per language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=KotKompot0&amp;theme=github_dark" alt="Stats" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=KotKompot0&amp;bg_color=0d1117&amp;color=00ADD8&amp;line=00ADD8&amp;point=FFFFFF&amp;area=true&amp;hide_border=true&amp;custom_title=Incident%20Timeline%20(aka%20commits)" alt="Activity graph" width="95%" />

</div>

### 🐍 Змейка ест мои контрибьюшены

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KotKompot0/KotKompot0/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/KotKompot0/KotKompot0/output/github-snake.svg" />
  <img alt="Snake animation" src="https://raw.githubusercontent.com/KotKompot0/KotKompot0/output/github-snake.svg" width="95%" />
</picture>

</div>

---

<div align="center">

<i>«Работает — не трогай. Не работает — перезапусти. Перезапуск не помог — читай логи»</i><br/>
<sub>— народная SRE-мудрость</sub>

<br/><br/>

<sub>Сделано с 🐹 <code>go build</code> и безграничной любовью к зелёным дашбордам</sub>

</div>
