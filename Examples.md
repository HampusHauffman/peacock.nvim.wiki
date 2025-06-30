### Here are exmples of config that does not fit in the README.md

```lua
{
  "hampushauffman/peacock.nvim",
  name = "peacock",
  lazy = false,
  config = function()
    ---@type PeacockOptions
    require("peacock").setup({ -- Colors 
      colors = {
        "#FDC38E",
        "#E1837F",
        "#97EDA2",
        "#F6F6B6",
        "#D0B5F3",
        "#E7A1D7",
        "#BCF4F5",
        "#FFFFFF",
      },
    })

    -- Now that the plugin is set up and highlights exist, you can link or override them:
    local set = vim.api.nvim_set_hl
    set(0, "WinSeparator", { link = "PeacockFg" })
    set(0, "FloatBorder", { link = "PeacockFg" })
    set(0, "LineNr", { link = "PeacockFg" })
    set(0, "FloatBorder", { link = "PeacockFg" })
    set(0, "FloatTitle", { link = "PeacockFg" })
    set(0, "Directory", { link = "PeacockFg" })

    -- Lualine
    set(0, "lualine_a_normal", { link = "PeacockBg" })
    set(0, "lualine_b_normal", { link = "PeacockFg" })
    vim.schedule(function() -- For some reason i needed this config to be delayed and so put it in schedule.
      set(
        0,
        "lualine_transitional_lualine_a_normal_to_StatusLine",
        { link = "PeacockFg" }
      )
    end)
  end,
}
```