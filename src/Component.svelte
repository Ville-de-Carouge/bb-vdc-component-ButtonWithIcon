<script>
  import { getContext } from "svelte"

  export let title
  export let icon
  export let size
  export let color_icon
  export let color_background
  export let color_hover

  const { styleable } = getContext("sdk")
  const component = getContext("component")
</script>

<div use:styleable={$component.styles}>
  <div class="container">
        <!-- Bouton avec une icône de téléchargement -->
        <button class="btn-icon" title="{title}" style="--color-background:{color_background}; --color-hover:{color_hover}">
            <i class="icon ph ph-{icon}" style="--size:{size}; --color-icon:{color_icon}"></i>
        </button>
    </div>
</div>

<style>
  .btn-icon {
    display: inline-flex;
    align-items: center; /* Aligne verticalement l'icône et le texte */
    padding: 6px 12px;
    background-color: var(--color-background);
    border: none;
    border-radius: var(--buttonBorderRadius);
    cursor: pointer;
  }

  /* Effet au survol (Hover) */
  .btn-icon:hover {
    background-color: var(--color-hover);
  }

  .btn-icon .icon {
    color: var(--color-icon);
    font-size: var(--size);
  }
</style>
