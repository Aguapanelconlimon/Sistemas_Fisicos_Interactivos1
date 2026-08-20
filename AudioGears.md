//"MAD WORLD Intento #5"

const { visualid } = createParams('visualid')

setcps(0.5)

$pad: note(`
    <
      [a3, c4] [a3, c4, e4] [f3, a3, c4] [f3, a3, c4, f4]
      [d3, f3, a3, c4] [d3, f3, a3, c4, a4] [e3, g3, b3] [a3, c4, e4]
      [a3, c4] [a3, c4, e4] [f3, a3, c4] [f3, a3, c4, f4]
      [d3, f3, a3, c4] [d3, f3, a3, c4, a4] [e3, g3, b3] [a3, c4, e4]
    >
  `)
  .s("triangle")
  .cutoff(perlin.range(350, 1000).slow(8))
  .attack(0.1)
  .release(4.0)
  .pan(sine.range(0.3, 0.7).slow(6))
  .delay(0.3)
  .delayfeedback(0.4)
  .room(0.95)
  .gain(0.35)
  .visualid("Pad")
  .osc()

$lead: note(`
    <
      ~ ~ [e4 ~ c4 ~] [e4 g4 f4 e4]
      [c4 b3 a3 ~] [d4 f4 e4 c4] [b3 ~ a3 ~] ~
      ~ ~ [e4 ~ c4 ~] [e4 g4 f4 e4]
      [c4 b3 a3 ~] [d4 f4 e4 c4] [b3 c4 a3 ~] ~
    >
  `)
  .s("triangle")
  .cutoff(1100)
  .attack(0.02)
  .release(2.0)
  .delay(0.5)
  .room(0.85)
  .gain(0.45)
  .visualid("Lead")
  .osc()

$bass: note(`
    <
      a1 a1 f1 f1 d1 d1 e1 a1
      a1 a1 f1 f1 d1 d1 e1 a1
    >
  `)
  .s("sine")
  .room(0.5)
  .gain(0.4)
  .visualid("Bass")
  .osc()
