Shiny で、１つのデータから複数のレンダーを生成してそれぞれ別々の領域に表示する方法として、
下に示すように、結果表示のメインの関数の中で、別の結果表示のレンダー生成を行うように組むことで実現できた。

    output$distPlot <- renderPlot({
      ### distPlot領域に関する処理

      output$summary <- renderPrint({
         ### summary領域に関する処理、renderPrint に対する主の関数
      })

      plot.ltm(result, type="ICC")  # renderPlot に対する主の関数
    })
