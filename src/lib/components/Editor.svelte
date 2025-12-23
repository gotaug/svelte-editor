<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { Editor } from '@tiptap/core';
  import StarterKit from '@tiptap/starter-kit';
  import Underline from '@tiptap/extension-underline';
  import TextAlign from '@tiptap/extension-text-align';
  import { TextStyle } from '@tiptap/extension-text-style';
  import FontFamily from '@tiptap/extension-font-family';
  import Color from '@tiptap/extension-color';
  import Highlight from '@tiptap/extension-highlight';
  import Link from '@tiptap/extension-link';
  import Image from '@tiptap/extension-image';
  import { Table } from '@tiptap/extension-table';
  import TableRow from '@tiptap/extension-table-row';
  import TableCell from '@tiptap/extension-table-cell';
  import TableHeader from '@tiptap/extension-table-header';
  import Code from '@tiptap/extension-code';
  import CodeBlock from '@tiptap/extension-code-block';
  import Blockquote from '@tiptap/extension-blockquote';
  import Superscript from '@tiptap/extension-superscript';
  import Subscript from '@tiptap/extension-subscript';
  import EditorToolbar from './toolbar/EditorToolbar.svelte';
  import PageFrame from './PageFrame.svelte';
  
  let element: HTMLDivElement;
  let editor: Editor;
  let showPageFrame = true;

  onMount(() => {
    editor = new Editor({
      element: element,
      extensions: [
        StarterKit,
        Underline,
        TextAlign.configure({
          types: ['heading', 'paragraph'],
        }),
        Color,
        TextStyle,
        FontFamily,
        Highlight.configure({ multicolor: true }),
        Link.configure({
          openOnClick: false,
        }),
        Image,
        Table.configure({
          resizable: true,
        }),
        TableRow,
        TableCell,
        TableHeader,
        Code,
        CodeBlock,
        Blockquote,
        Superscript,
        Subscript,
      ],
      content: '<p>Start typing your document here...</p>',
      editorProps: {
        attributes: {
          class: 'prose prose-sm sm:prose lg:prose-lg xl:prose-2xl focus:outline-none p-4 min-h-[400px] max-w-none'
        }
      }
    });
  });

  onDestroy(() => {
    if (editor) {
      editor.destroy();
    }
  });
</script>

<div class="border border-gray-300 rounded-lg overflow-hidden bg-white dark:bg-gray-800">
  {#if editor}
    <EditorToolbar {editor} bind:showPageFrame />
  {/if}
  
  {#if showPageFrame}
    <PageFrame>
      <div bind:this={element} class="bg-white dark:bg-gray-900"></div>
    </PageFrame>
  {:else}
    <div bind:this={element} class="bg-white dark:bg-gray-900 p-4 min-h-[400px]"></div>
  {/if}
</div>
