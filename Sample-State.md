```js
{
  entities: {
    fastest: {
        directions: [{instruction, duration, distance},{instruction2, duration2, distance2},...],
        route: [[lng, lat],[lng2, lat2],...]
    },
    safest: {
        directions: [{instruction3, duration3, distance3},{instruction4, duration4, distance4},...],
        route: [[lng3, lat3],[lng4, lat4],...]
    }
  },
  ui: {
    setMap: true,
    setRoute: null,
    showAllDirections: false,
    showDZ: false,
    showHeat: false,
    showSearch: true,
    showTripInfo: false,
    showTurnByTurn: false
  }
}